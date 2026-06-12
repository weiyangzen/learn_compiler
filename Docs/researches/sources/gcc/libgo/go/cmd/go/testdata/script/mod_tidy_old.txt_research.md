# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_tidy_old.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_tidy_old`. It uses the script test harness to validate module graph cleanup and requirement pruning, `go list` package and module reporting, `replace` directive rewriting and local module substitution, and 3 more; the lead scenario is: 'go mod tidy' should remove content sums for module versions that aren't in the build list. It should preserve go.mod sums for module versions that are in the module graph though. Verifies golang.org/issue/33008.

## Important APIs/data structures
The primary script-test API surface is `go mod tidy`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require`, `replace` directives. Key inline data structures and fixtures are `go.mod` declares module `m` with `go`, `require`, `replace` directives, `go.sum` carries supporting fixture text beginning with `golang.org/x/text v0.0.0-20170915032832-14c0d48ead0c h1:pvCb`, `r/go.mod` declares module `example.com/r` with `require` directives, `use.go` defines package `use` and imports `example.com/r`, and 1 more. Named entities under test include module `m`, module `example.com/r`, import `example.com/r`, import `rsc.io/quote`, package `use`.

## Control flow
The script drives the scenario in command order: `go mod tidy`. Between and after those commands it validates state with `! grep '^rsc.io/quote v1.5.0 h1:' go.sum`, `grep '^rsc.io/quote v1.5.0/go.mod h1:' go.sum`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `go.sum`, `r/go.mod`, `use.go`, `r/use.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `go.sum`, `r/go.mod`, `use.go`, `r/use.go`. Harness-side dependencies include `grep` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `go list` package and module reporting, `replace` directive rewriting and local module substitution, and 3 more path rather than with a standalone library API. Inline modules `m`, `example.com/r` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `example.com/r`, `rsc.io/quote`, which force the loader to cross module boundaries or query versions. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result.

## Test/build signals
Primary build/test signals come from `go mod tidy`. Pass/fail is refined by `! grep '^rsc.io/quote v1.5.0 h1:' go.sum`, `grep '^rsc.io/quote v1.5.0/go.mod h1:' go.sum`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
