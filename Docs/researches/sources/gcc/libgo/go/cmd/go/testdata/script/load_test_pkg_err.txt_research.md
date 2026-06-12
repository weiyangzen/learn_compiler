# Research: sources/gcc/libgo/go/cmd/go/testdata/script/load_test_pkg_err.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises package loading behavior for test pkg err. Embedded fixtures (5) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Tests issue 37971. Check that tests are still loaded even when the package has an error..

## Important APIs/Data Structures
Primary `go` entrypoints: list. Observed assertion primitives: cmp, stdout. Embedded data structures are the inline fixtures such as want_stdout, go.mod, d.go, d2.go, d_test.go.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. It then runs 2 `go` invocations centered on list. Each stage is validated with harness checks such as cmp, stdout. The tail of the file embeds 5 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Inline dependencies include fixture files like want_stdout, go.mod, d.go, d2.go, d_test.go.

## Integration Points
The test integrates with GOPATH package discovery, import resolution, and load error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (want_stdout),  (go.mod; module d),  (d.go; package d; imports net/http),  (d2.go), and 1 more.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Golden-file and regex assertions can fail after legitimate formatting changes, so maintenance requires keeping diagnostics and metadata shape stable.

## Test/Build Signals
Primary pass signal: the scripted `list` invocations exit with the expected success or failure status. Observable checks come from cmp, stdout assertions emitted by the harness. Fixture-backed comparisons matter as well, because 5 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
