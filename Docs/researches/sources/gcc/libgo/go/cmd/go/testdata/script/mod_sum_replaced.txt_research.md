# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_sum_replaced.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_sum_replaced`. It uses the script test harness to validate module graph cleanup and requirement pruning, `replace` directive rewriting and local module substitution, module checksum lookup and `go.sum` maintenance, and 4 more; the lead scenario is: After 'go get', the go.sum file should contain the sum for the module.

## Important APIs/data structures
The primary script-test API surface is `go get rsc.io/quote@v1.5.0`, `go mod edit -replace rsc.io/quote@v1.5.0=rsc.io/quote@v1.5.1`, `go mod tidy`, `go mod vendor`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `require` directives. Key inline data structures and fixtures are `go.mod` declares module `golang.org/issue/27868` with `require` directives, `main.go` defines package `main` and imports `rsc.io/quote`. Named entities under test include module `golang.org/issue/27868`, import `rsc.io/quote`, package `main`.

## Control flow
The script drives the scenario in command order: `go get rsc.io/quote@v1.5.0`, `go mod edit -replace rsc.io/quote@v1.5.0=rsc.io/quote@v1.5.1`, `go mod tidy`, `go mod vendor`. Between and after those commands it validates state with `env GO111MODULE=on`, `grep 'rsc.io/quote v1.5.0' go.sum`, `grep 'rsc.io/quote v1.5.1' go.sum`, `cp go.sum go.sum.tidy`, `grep 'rsc.io/quote v1.5.1' go.sum`, `cmp go.sum go.sum.tidy`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `main.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod`, `main.go`. Harness-side dependencies include `grep` assertions, `cmp` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `replace` directive rewriting and local module substitution, module checksum lookup and `go.sum` maintenance, and 4 more path rather than with a standalone library API. Inline modules `golang.org/issue/27868` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `rsc.io/quote`, which force the loader to cross module boundaries or query versions. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result.

## Test/build signals
Primary build/test signals come from `go get rsc.io/quote@v1.5.0`, `go mod edit -replace rsc.io/quote@v1.5.0=rsc.io/quote@v1.5.1`, `go mod tidy`, `go mod vendor`. Pass/fail is refined by `env GO111MODULE=on`, `grep 'rsc.io/quote v1.5.0' go.sum`, `grep 'rsc.io/quote v1.5.1' go.sum`, `cp go.sum go.sum.tidy`, `grep 'rsc.io/quote v1.5.1' go.sum`, `cmp go.sum go.sum.tidy`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
