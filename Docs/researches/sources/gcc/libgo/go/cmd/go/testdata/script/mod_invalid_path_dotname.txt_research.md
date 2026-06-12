# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_invalid_path_dotname.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_invalid_path_dotname`. It uses the script test harness to validate module graph cleanup and requirement pruning, `go list` package and module reporting, module version query resolution, and 3 more; the lead scenario is: Test that an import path containing an element with a leading dot in another module is valid.

## Important APIs/data structures
The primary script-test API surface is `go get example.com/dotname/.dot`, `go list -m example.com/dotname`, `go get example.com/dotname/.dot@latest`, `go get .`, `go list example.com/dotname/.dot`, `go list .`, and 1 more, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `go.mod.empty` carries supporting fixture text beginning with `module m`, `go.sum` carries supporting fixture text beginning with `example.com/dotname v1.0.0 h1:Q0JMAn464CnwFVCshs1n4+f5EFiW/e`, `use.go` defines package `use` and imports `example.com/dotname/.dot`. Named entities under test include module `m`, import `example.com/dotname/.dot`, package `use`.

## Control flow
The script drives the scenario in command order: `go get example.com/dotname/.dot`, `go list -m example.com/dotname`, `go get example.com/dotname/.dot@latest`, `go list -m example.com/dotname`, `go get .`, `go list -m example.com/dotname`, `go list example.com/dotname/.dot`, `go list .`, and 2 more. Between and after those commands it validates state with `cp go.mod.empty go.mod`, `stdout '^example.com/dotname v1.0.0$'`, `cp go.mod.empty go.mod`, `stdout '^example.com/dotname v1.0.0$'`, `cp go.mod.empty go.mod`, `stdout '^example.com/dotname v1.0.0$'`, `stdout '^example.com/dotname/.dot$'`, `stdout '^m$'`, `cp go.mod.empty go.mod`, `stdout '^example.com/dotname v1.0.0$'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod.empty`, `go.sum`, `use.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod.empty`, `go.sum`, `use.go`. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `go list` package and module reporting, module version query resolution, and 3 more path rather than with a standalone library API. Inline modules `m` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `example.com/dotname/.dot`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go get example.com/dotname/.dot`, `go list -m example.com/dotname`, `go get example.com/dotname/.dot@latest`, `go list -m example.com/dotname`, `go get .`, `go list -m example.com/dotname`, `go list example.com/dotname/.dot`, `go list .`, and 2 more. Pass/fail is refined by `cp go.mod.empty go.mod`, `stdout '^example.com/dotname v1.0.0$'`, `cp go.mod.empty go.mod`, `stdout '^example.com/dotname v1.0.0$'`, `cp go.mod.empty go.mod`, `stdout '^example.com/dotname v1.0.0$'`, `stdout '^example.com/dotname/.dot$'`, `stdout '^m$'`, `cp go.mod.empty go.mod`, `stdout '^example.com/dotname v1.0.0$'`, which verify module listings, diagnostics, rewritten files, or existence checks.
