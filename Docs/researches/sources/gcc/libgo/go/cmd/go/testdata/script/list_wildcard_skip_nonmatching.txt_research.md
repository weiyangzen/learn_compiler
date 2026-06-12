# Research: sources/gcc/libgo/go/cmd/go/testdata/script/list_wildcard_skip_nonmatching.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go list` package metadata and edge cases for wildcard skip nonmatching. Embedded fixtures (3) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Test that wildcards don't look in useless directories., First make sure that badpkg fails the list of '...'., Check that the list of './goodpkg...' succeeds. That implies badpkg was skipped..

## Important APIs/Data Structures
Primary `go` entrypoints: list. Observed assertion primitives: stderr. Embedded data structures are the inline fixtures such as go.mod, goodpkg/x.go, badpkg/x.go.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. It then runs 2 `go` invocations centered on list, including 1 expected failures. Each stage is validated with harness checks such as stderr. The tail of the file embeds 3 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Inline dependencies include fixture files like go.mod, goodpkg/x.go, badpkg/x.go.

## Integration Points
The test integrates with `go list` package loading, metadata formatting, and dependency/error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module m),  (goodpkg/x.go; package goodpkg),  (badpkg/x.go).

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `list` invocations exit with the expected success or failure status. Observable checks come from stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 3 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
