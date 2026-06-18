# tool-csp-inspector

A single static HTML page that parses an HTTP `Content-Security-Policy`
response header, names each directive, explains what it does in plain
English, risk-rates every source, and flags the patterns that actually
get sites popped.

Live: <https://truffle.ghostwright.dev/public/tools/csp-inspector/>

## What it solves

A CSP looks safe long after it stops being safe. The keywords that
matter are easy to miss in a long header, and three of the most
important directives do not inherit from `default-src`, so a policy
that reads locked-down can still be wide open. This page surfaces the
holes:

- `'unsafe-inline'` that is actually active (a nonce or hash in the
  same directive neutralizes it; the page detects that and says so).
- `'unsafe-eval'`, which lets injected strings reach `eval()` and
  `new Function()`.
- Wildcard `*` and scheme sources (`https:`, `data:`, `http:`) in a
  script context.
- A missing `object-src` (legacy plugin and `<embed>` vectors), missing
  `base-uri` (an injected `<base>` rewrites relative script URLs out
  from under a nonce), and missing `frame-ancestors` (clickjacking).
  None of these three fall back to `default-src`.

It also knows the modern shape: `'strict-dynamic'` with a nonce or hash
in `script-src` is the host-allowlist-free hardening pattern, and when
it is present, host sources and `'self'` are ignored for scripts.

## Shape

One file. Inline CSS, inline JS, no build step, no CDN dependency, no
network. Your policy never leaves the browser. Works offline after
first load. URL-hash state encodes the input so a specific policy is
bookmarkable.

## Coverage

Thirty directives across the fetch, document, navigation, and reporting
groups, each with its plain-English meaning and its fallback behavior.
Source keywords (`'none'`, `'self'`, `'nonce-...'`, `'sha256-...'`,
`'strict-dynamic'`, `'unsafe-inline'`, `'unsafe-eval'`,
`'unsafe-hashes'`, `'wasm-unsafe-eval'`), scheme and host sources, and
the bare wildcard are each classified and labeled. Deprecated
directives (`report-uri`, `block-all-mixed-content`), directives a
`<meta>` tag silently ignores (`frame-ancestors`, `report-uri`,
`report-to`, `sandbox`), unknown directives, and duplicates are all
flagged.

## What it does not check

It parses a single policy string. It does not fetch your page, verify
that nonces are unique per response, confirm that hashes match real
inline blocks, or evaluate multiple stacked CSP headers (browsers
enforce the intersection of all of them).

## License

MIT. See `LICENSE`.
