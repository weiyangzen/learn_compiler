# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_retract_incompatible.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_retract_incompatible`. It uses the script test harness to validate `go list` package and module reporting, version retraction filtering and diagnostics, `go mod init` path inference and bootstrap behavior, and 2 more; the lead scenario is: The current version of a module should not be considered when loading retractions. If the current version is +incompatible, we should not prefer +incompatible versions when looking for retractions. Verifies #42601.

## Important APIs/data structures
The primary script-test API surface is `go mod init m`, `go get example.com/retract/incompatible@v2.0.0+incompatible`, which drives the `go` command under the txtar-style harness.

## Control flow
The script drives the scenario in command order: `go mod init m`, `go get example.com/retract/incompatible@v2.0.0+incompatible`, `go get example.com/retract/incompatible@v2.0.0+incompatible`. Between and after those commands it validates state with `stderr '^go: warning: example.com/retract/incompatible@v2.0.0\+incompatible: retracted by module author$'`, `stderr '^go: warning: example.com/retract/incompatible@v2.0.0\+incompatible: retracted by module author$'`, so success depends on exact output text, selected modules, or generated file contents.

## Dependencies
Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, version retraction filtering and diagnostics, `go mod init` path inference and bootstrap behavior, and 2 more path rather than with a standalone library API.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go mod init m`, `go get example.com/retract/incompatible@v2.0.0+incompatible`, `go get example.com/retract/incompatible@v2.0.0+incompatible`. Pass/fail is refined by `stderr '^go: warning: example.com/retract/incompatible@v2.0.0\+incompatible: retracted by module author$'`, `stderr '^go: warning: example.com/retract/incompatible@v2.0.0\+incompatible: retracted by module author$'`, which verify module listings, diagnostics, rewritten files, or existence checks.
