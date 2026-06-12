# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_proxy_invalid.txt

## Purpose
This script is a `cmd/go` behavior fixture for `mod_proxy_invalid`. It exercises `go list` package and module reporting, module proxy transport, fallback, and error handling, module-aware test loading and caching through `! go list -m rsc.io/quote@latest`, `! go list -m rsc.io/quote@1.5.2`, using inline fixtures to pin the expected module-graph or package-loading outcome.

## Important APIs/data structures
The primary script-test API surface is `! go list -m rsc.io/quote@latest`, `! go list -m rsc.io/quote@1.5.2`, which drives the `go` command under the txtar-style harness.

## Control flow
The script drives the scenario in command order: `! go list -m rsc.io/quote@latest`, `! go list -m rsc.io/quote@1.5.2`. Between and after those commands it validates state with `env GO111MODULE=on`, `env GOPROXY=$GOPROXY/invalid`, `stderr '^go: module rsc.io/quote: invalid response from proxy "'$GOPROXY'": invalid character ''i'' looking for beginning of value$'`, `stderr '^go: rsc.io/quote@1.5.2: invalid version: invalid response from proxy "'$GOPROXY'": invalid character ''i'' looking for beginning of value$'`, so success depends on exact output text, selected modules, or generated file contents.

## Dependencies
Environment preconditions include `GO111MODULE=on`, `GOPROXY=$GOPROXY/invalid`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, module proxy transport, fallback, and error handling, module-aware test loading and caching path rather than with a standalone library API. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior.

## Test/build signals
Primary build/test signals come from `! go list -m rsc.io/quote@latest`, `! go list -m rsc.io/quote@1.5.2`. Pass/fail is refined by `env GO111MODULE=on`, `env GOPROXY=$GOPROXY/invalid`, `stderr '^go: module rsc.io/quote: invalid response from proxy "'$GOPROXY'": invalid character ''i'' looking for beginning of value$'`, `stderr '^go: rsc.io/quote@1.5.2: invalid version: invalid response from proxy "'$GOPROXY'": invalid character ''i'' looking for beginning of value$'`, which verify module listings, diagnostics, rewritten files, or existence checks.
