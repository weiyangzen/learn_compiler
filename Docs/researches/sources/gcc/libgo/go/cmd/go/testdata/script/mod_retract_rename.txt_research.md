# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_retract_rename.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_retract_rename`. It uses the script test harness to validate `go list` package and module reporting, version retraction filtering and diagnostics, module checksum lookup and `go.sum` maintenance, and 3 more; the lead scenario is: Populate go.sum.

## Important APIs/data structures
The primary script-test API surface is `go get`, `go list -m -retracted -f '{{with .Retracted}}retracted{{end}}' example.com/retract/rename`, `go list -m -u -f '{{with .Retracted}}retracted{{end}}' example.com/retract/rename`, `! go get example.com/retract/rename`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require` directives. Key inline data structures and fixtures are `go.mod` declares module `example.com/use` with `go`, `require` directives, `use.go` defines package `use` and imports `example.com/retract/rename`. Named entities under test include module `example.com/use`, import `example.com/retract/rename`, package `use`.

## Control flow
The script drives the scenario in command order: `go get`, `go list -m -retracted -f '{{with .Retracted}}retracted{{end}}' example.com/retract/rename`, `go list -m -u -f '{{with .Retracted}}retracted{{end}}' example.com/retract/rename`, `go get`, `! go get example.com/retract/rename`. Between and after those commands it validates state with `stderr '^go: warning: example.com/retract/rename@v1.0.0-bad: retracted by module author: bad$'`, `stderr 'module declares its path as: example.com/retract/newname'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `use.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `use.go`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, version retraction filtering and diagnostics, module checksum lookup and `go.sum` maintenance, and 3 more path rather than with a standalone library API. Inline modules `example.com/use` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `example.com/retract/rename`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go get`, `go list -m -retracted -f '{{with .Retracted}}retracted{{end}}' example.com/retract/rename`, `go list -m -u -f '{{with .Retracted}}retracted{{end}}' example.com/retract/rename`, `go get`, `! go get example.com/retract/rename`. Pass/fail is refined by `stderr '^go: warning: example.com/retract/rename@v1.0.0-bad: retracted by module author: bad$'`, `stderr 'module declares its path as: example.com/retract/newname'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
