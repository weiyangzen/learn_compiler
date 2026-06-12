# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_install_hint.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_install_hint`. It uses the script test harness to validate `replace` directive rewriting and local module substitution, `go mod init` path inference and bootstrap behavior, versioned `go install` package resolution, and 1 more; the lead scenario is: Module is replaced but not required. No hint appears as no module is suggested.

## Important APIs/data structures
The primary script-test API surface is `go mod init m`, `go mod edit -replace=github.com/notrequired@v0.5.0=github.com/doesnotexist@v0.5.0`, `! go install github.com/notrequired`, which drives the `go` command under the txtar-style harness.

## Control flow
The script drives the scenario in command order: `go mod init m`, `go mod edit -replace=github.com/notrequired@v0.5.0=github.com/doesnotexist@v0.5.0`, `! go install github.com/notrequired`. Between and after those commands it validates state with `! stderr 'to add it:'`, so success depends on exact output text, selected modules, or generated file contents.

## Dependencies
Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `replace` directive rewriting and local module substitution, `go mod init` path inference and bootstrap behavior, versioned `go install` package resolution, and 1 more path rather than with a standalone library API. Executable package selection is part of the integration surface because the script asks `cmd/go` to resolve runnable packages by path and version.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go mod init m`, `go mod edit -replace=github.com/notrequired@v0.5.0=github.com/doesnotexist@v0.5.0`, `! go install github.com/notrequired`. Pass/fail is refined by `! stderr 'to add it:'`, which verify module listings, diagnostics, rewritten files, or existence checks.
