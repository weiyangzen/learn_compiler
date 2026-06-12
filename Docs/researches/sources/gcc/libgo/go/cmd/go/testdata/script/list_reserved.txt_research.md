# Research: sources/gcc/libgo/go/cmd/go/testdata/script/list_reserved.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go list` package metadata and edge cases for reserved. The inline comments show the author intent: https://golang.org/issue/37641: the paths "example" and "test" are reserved, for end users, and must never exist in the standard library..

## Important APIs/Data Structures
Primary `go` entrypoints: list. Observed assertion primitives: stderr.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. It then runs 1 `go` invocations centered on list. Each stage is validated with harness checks such as stderr. The script also includes 1 non-`go` negative checks to confirm failure paths outside the command runner.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures.

## Integration Points
The test integrates with `go list` package loading, metadata formatting, and dependency/error reporting.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `list` invocations exit with the expected success or failure status. Observable checks come from stderr assertions emitted by the harness. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
