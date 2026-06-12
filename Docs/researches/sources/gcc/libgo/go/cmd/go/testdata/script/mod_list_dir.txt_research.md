# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_list_dir.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_list_dir`. It uses the script test harness to validate `go list` package and module reporting, module checksum lookup and `go.sum` maintenance, missing-import resolution and package-to-module selection, and 2 more; the lead scenario is: go list with path to directory should work

## Important APIs/data structures
The primary script-test API surface is `go get`, `go list -f '{{.ImportPath}}' $GOROOT/src/math`, `go list -f '{{.ImportPath}}' .`, `go mod download rsc.io/quote@v1.5.2`, `go list -f '{{.ImportPath}}' $GOPATH/pkg/mod/rsc.io/quote@v1.5.2`, `go list -f '{{.ImportPath}}' $GOPATH/pkg/mod/rsc.io/sampler@v1.3.0`, and 3 more, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `require` directives. Key inline data structures and fixtures are `go.mod` declares module `x` with `require` directives, `x.go` defines package `x` and imports `rsc.io/quote`. Named entities under test include module `x`, import `rsc.io/quote`, package `x`.

## Control flow
The script drives the scenario in command order: `go get`, `go list -f '{{.ImportPath}}' $GOROOT/src/math`, `go list -f '{{.ImportPath}}' $GOROOT/src/math`, `go list -f '{{.ImportPath}}' .`, `go mod download rsc.io/quote@v1.5.2`, `go list -f '{{.ImportPath}}' $GOPATH/pkg/mod/rsc.io/quote@v1.5.2`, `go list -f '{{.ImportPath}}' $GOPATH/pkg/mod/rsc.io/sampler@v1.3.0`, `go get rsc.io/sampler@v1.3.1`, and 2 more. Between and after those commands it validates state with `[short] skip`, `env GO111MODULE=off`, `stdout ^math$`, `env GO111MODULE=on`, `stdout ^math$`, `stdout ^x$`, `stdout '^rsc.io/quote$'`, `stdout '^rsc.io/sampler$'`, `stdout '^rsc.io/sampler$'`, `stderr 'outside main module or its selected dependencies'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `x.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=off`, `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod`, `x.go`. Harness-side dependencies include `stdout` assertions, `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, module checksum lookup and `go.sum` maintenance, missing-import resolution and package-to-module selection, and 2 more path rather than with a standalone library API. Inline modules `x` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `rsc.io/quote`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go get`, `go list -f '{{.ImportPath}}' $GOROOT/src/math`, `go list -f '{{.ImportPath}}' $GOROOT/src/math`, `go list -f '{{.ImportPath}}' .`, `go mod download rsc.io/quote@v1.5.2`, `go list -f '{{.ImportPath}}' $GOPATH/pkg/mod/rsc.io/quote@v1.5.2`, `go list -f '{{.ImportPath}}' $GOPATH/pkg/mod/rsc.io/sampler@v1.3.0`, `go get rsc.io/sampler@v1.3.1`, and 2 more. Pass/fail is refined by `env GO111MODULE=off`, `stdout ^math$`, `env GO111MODULE=on`, `stdout ^math$`, `stdout ^x$`, `stdout '^rsc.io/quote$'`, `stdout '^rsc.io/sampler$'`, `stdout '^rsc.io/sampler$'`, `stderr 'outside main module or its selected dependencies'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
