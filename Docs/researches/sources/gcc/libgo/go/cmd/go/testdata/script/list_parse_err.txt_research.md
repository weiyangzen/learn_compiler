# Research: sources/gcc/libgo/go/cmd/go/testdata/script/list_parse_err.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go list` package metadata and edge cases for parse err. Embedded fixtures (4) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: 'go list' without -e should fail and print errors on stderr., 'go list -e' should report imports, even if some files have parse errors, before the import block..

## Important APIs/Data Structures
Primary `go` entrypoints: list. Observed assertion primitives: stderr, stdout. Embedded data structures are the inline fixtures such as go.mod, p/a.go, p/b.go, t/t_test.go.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. It then runs 7 `go` invocations centered on list, including 4 expected failures. Each stage is validated with harness checks such as stderr, stdout. The tail of the file embeds 4 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Inline dependencies include fixture files like go.mod, p/a.go, p/b.go, t/t_test.go.

## Integration Points
The test integrates with `go list` package loading, metadata formatting, and dependency/error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module m),  (p/a.go; package a; imports fmt),  (p/b.go),  (t/t_test.go; package t; imports testing).

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `list` invocations exit with the expected success or failure status. Observable checks come from stderr, stdout assertions emitted by the harness. Fixture-backed comparisons matter as well, because 4 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
