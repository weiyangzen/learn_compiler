# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_import_issue42891.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_import_issue42891`. It uses the script test harness to validate `go list` package and module reporting, `go mod init` path inference and bootstrap behavior, missing-import resolution and package-to-module selection, and 1 more; the lead scenario is: If an import declaration is an absolute path, most commands should report an error instead of going into an infinite loop. Verifies golang.org/issue/42891.

## Important APIs/data structures
The primary script-test API surface is `go list .`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `go.mod` declares module `m` with `go` directives, `m.go` defines package `m` and imports `/`. Named entities under test include module `m`, import `/`, package `m`.

## Control flow
The script drives the scenario in command order: `go list .`. Between and after those commands it validates state with `stdout '^m$'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `m.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `m.go`. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, `go mod init` path inference and bootstrap behavior, missing-import resolution and package-to-module selection, and 1 more path rather than with a standalone library API. Inline modules `m` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `/`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go list .`. Pass/fail is refined by `stdout '^m$'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
