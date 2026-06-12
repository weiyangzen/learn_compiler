# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_retention.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_retention`. It uses the script test harness to validate module graph cleanup and requirement pruning, lazy module loading and graph horizon selection, `go list` package and module reporting, and 5 more; the lead scenario is: Regression test for golang.org/issue/34822: the 'go' command should prefer not to update the go.mod file if the changes only affect formatting, and should only remove redundant requirements in 'go mod tidy'.

## Important APIs/data structures
The primary script-test API surface is `go list -mod=mod all`, `go list all`, `go mod tidy`, `go mod edit -fmt`, `go mod vendor`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require` directives. Key inline data structures and fixtures are `go.mod.tidy` carries supporting fixture text beginning with `module m`, `x.go` defines package `x` and imports `rsc.io/quote`, `go.mod.crlf` carries supporting fixture text beginning with `module m`, `go.mod.unsorted` carries supporting fixture text beginning with `module m`, and 5 more. Named entities under test include module `m`, import `rsc.io/quote`, package `x`.

## Control flow
The script drives the scenario in command order: `go list -mod=mod all`, `go list all`, `go mod tidy`, `go list all`, `go mod edit -fmt`, `go list -mod=mod all`, `go list all`, `go list all`, and 3 more. Between and after those commands it validates state with `env GO111MODULE=on`, `[short] skip`, `cp go.mod.tidy go.mod`, `cmp go.mod go.mod.tidy`, `cp go.mod.crlf go.mod`, `cmp go.mod go.mod.crlf`, `cmp go.mod go.mod.tidy`, `cp go.mod.unsorted go.mod`, `cmp go.mod go.mod.unsorted`, `cmp go.mod go.mod.tidy`, and 11 more, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod.tidy`, `x.go`, `go.mod.crlf`, `go.mod.unsorted`, `go.mod.indirect`, `go.mod.toodirect`, and 3 more, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod.tidy`, `x.go`, `go.mod.crlf`, `go.mod.unsorted`, `go.mod.indirect`, `go.mod.toodirect`, `go.mod.redundant`, `go.mod.nogo`, and 1 more. Harness-side dependencies include `cmp` assertions, `cmpenv` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, lazy module loading and graph horizon selection, `go list` package and module reporting, and 5 more path rather than with a standalone library API. Inline modules `m` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `rsc.io/quote`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result.

## Test/build signals
Primary build/test signals come from `go list -mod=mod all`, `go list all`, `go mod tidy`, `go list all`, `go mod edit -fmt`, `go list -mod=mod all`, `go list all`, `go list all`, and 3 more. Pass/fail is refined by `env GO111MODULE=on`, `cp go.mod.tidy go.mod`, `cmp go.mod go.mod.tidy`, `cp go.mod.crlf go.mod`, `cmp go.mod go.mod.crlf`, `cmp go.mod go.mod.tidy`, `cp go.mod.unsorted go.mod`, `cmp go.mod go.mod.unsorted`, `cmp go.mod go.mod.tidy`, `cp go.mod.indirect go.mod`, and 10 more, which verify module listings, diagnostics, rewritten files, or existence checks.
