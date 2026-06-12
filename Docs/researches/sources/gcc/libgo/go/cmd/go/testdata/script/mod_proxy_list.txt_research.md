# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_proxy_list.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_proxy_list`. It uses the script test harness to validate `go list` package and module reporting, module proxy transport, fallback, and error handling, module-aware test loading and caching; the lead scenario is: Proxy that can't serve should fail.

## Important APIs/data structures
The primary script-test API surface is `! go get rsc.io/quote@v1.0.0`, `go get rsc.io/quote@v1.1.0`, `! go get rsc.io/quote@v1.2.0`, `! go get rsc.io/quote@v1.3.0`, `go get rsc.io/quote@v1.2.0`, `go get rsc.io/quote@v1.3.0`, and 1 more, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module` directives. Key inline data structures and fixtures are `go.mod` declares module `x`. Named entities under test include module `x`.

## Control flow
The script drives the scenario in command order: `! go get rsc.io/quote@v1.0.0`, `go get rsc.io/quote@v1.1.0`, `! go get rsc.io/quote@v1.2.0`, `! go get rsc.io/quote@v1.3.0`, `go get rsc.io/quote@v1.2.0`, `go get rsc.io/quote@v1.3.0`, `! go get rsc.io/quote@v1.4.0`. Between and after those commands it validates state with `env GO111MODULE=on`, `env proxy=$GOPROXY`, `env GOPROXY=$proxy/404`, `stderr '404 Not Found'`, `env GOPROXY=$proxy/404,$proxy/410,$proxy`, `env GOPROXY=$proxy/403,$proxy`, `stderr 'reading.*/403/rsc.io/.*: 403 Forbidden'`, `env GOPROXY=$proxy/500,$proxy`, `stderr 'reading.*/500/rsc.io/.*: 500 Internal Server Error'`, `env GOPROXY=$proxy/403|https://0.0.0.0|$proxy`, and 3 more, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`, `proxy=$GOPROXY`, `GOPROXY=$proxy/404`, `GOPROXY=$proxy/404,$proxy/410,$proxy`, `GOPROXY=$proxy/403,$proxy`, `GOPROXY=$proxy/500,$proxy`, and 3 more. The scenario depends on inline fixture files `go.mod`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, module proxy transport, fallback, and error handling, module-aware test loading and caching path rather than with a standalone library API. Inline modules `x` act as the upstream and downstream graph nodes that `cmd/go` resolves.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior.

## Test/build signals
Primary build/test signals come from `! go get rsc.io/quote@v1.0.0`, `go get rsc.io/quote@v1.1.0`, `! go get rsc.io/quote@v1.2.0`, `! go get rsc.io/quote@v1.3.0`, `go get rsc.io/quote@v1.2.0`, `go get rsc.io/quote@v1.3.0`, `! go get rsc.io/quote@v1.4.0`. Pass/fail is refined by `env GO111MODULE=on`, `env proxy=$GOPROXY`, `env GOPROXY=$proxy/404`, `stderr '404 Not Found'`, `env GOPROXY=$proxy/404,$proxy/410,$proxy`, `env GOPROXY=$proxy/403,$proxy`, `stderr 'reading.*/403/rsc.io/.*: 403 Forbidden'`, `env GOPROXY=$proxy/500,$proxy`, `stderr 'reading.*/500/rsc.io/.*: 500 Internal Server Error'`, `env GOPROXY=$proxy/403|https://0.0.0.0|$proxy`, and 3 more, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
