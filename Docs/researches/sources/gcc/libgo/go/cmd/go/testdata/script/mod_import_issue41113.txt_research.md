# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_import_issue41113.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_import_issue41113`. It uses the script test harness to validate module graph cleanup and requirement pruning, `go list` package and module reporting, module version query resolution, and 4 more; the lead scenario is: Regression test for https://golang.org/issue/41113. When resolving a missing import path, the inability to add the package from one module path should not interfere with adding a nested path.

## Important APIs/data structures
The primary script-test API surface is `go mod tidy`, `go list -m all`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require` directives. Key inline data structures and fixtures are `go.mod` declares module `golang.org/issue/41113` with `go`, `require` directives, `x.go` defines package `issue41113` and imports `example.com/split-incompatible/subpkg`. Named entities under test include module `golang.org/issue/41113`, import `example.com/split-incompatible/subpkg`, package `issue41113`.

## Control flow
The script drives the scenario in command order: `go mod tidy`, `go list -m all`. Between and after those commands it validates state with `stdout '^example.com/split-incompatible/subpkg v0\.1\.0$'`, `! stdout '^example.com/split-incompatible .*'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `x.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `x.go`. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `go list` package and module reporting, module version query resolution, and 4 more path rather than with a standalone library API. Inline modules `golang.org/issue/41113` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `example.com/split-incompatible/subpkg`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior.

## Test/build signals
Primary build/test signals come from `go mod tidy`, `go list -m all`. Pass/fail is refined by `stdout '^example.com/split-incompatible/subpkg v0\.1\.0$'`, `! stdout '^example.com/split-incompatible .*'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
