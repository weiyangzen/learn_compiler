# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_init_tidy.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_init_tidy`. It uses the script test harness to validate module graph cleanup and requirement pruning, module checksum lookup and `go.sum` maintenance, vendor-mode package pattern resolution, and 3 more; the lead scenario is: 'go mod init' should not recommend 'go mod tidy' in an empty directory (one that contains no non-hidden .go files or subdirectories).

## Important APIs/data structures
The primary script-test API surface is `go mod init m`, which drives the `go` command under the txtar-style harness. Key inline data structures and fixtures are `empty/empty.txt` carries supporting fixture text beginning with `Not a .go file. Still counts as an empty project.`, `empty/.hidden/empty.go`, `empty/_hidden/empty.go`, `pkginroot/hello.go` defines package `vendorimport`, and 1 more. Named entities under test include package `vendorimport`.

## Control flow
The script drives the scenario in command order: `go mod init m`, `go mod init m`, `go mod init m`. Between and after those commands it validates state with `cd empty`, `! stderr tidy`, `cd ..`, `cd pkginroot`, `stderr '^go: to add module requirements and sums:\n\tgo mod tidy$'`, `cd ..`, `cd subdir`, `stderr '^go: to add module requirements and sums:\n\tgo mod tidy$'`, `cd ..`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `empty/empty.txt`, `empty/.hidden/empty.go`, `empty/_hidden/empty.go`, `pkginroot/hello.go`, `subdir/sub/empty.txt`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `empty/empty.txt`, `empty/.hidden/empty.go`, `empty/_hidden/empty.go`, `pkginroot/hello.go`, `subdir/sub/empty.txt`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, module checksum lookup and `go.sum` maintenance, vendor-mode package pattern resolution, and 3 more path rather than with a standalone library API. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go mod init m`, `go mod init m`, `go mod init m`. Pass/fail is refined by `cd empty`, `! stderr tidy`, `cd ..`, `cd pkginroot`, `stderr '^go: to add module requirements and sums:\n\tgo mod tidy$'`, `cd ..`, `cd subdir`, `stderr '^go: to add module requirements and sums:\n\tgo mod tidy$'`, `cd ..`, which verify module listings, diagnostics, rewritten files, or existence checks.
