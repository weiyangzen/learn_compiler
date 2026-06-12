# Research: sources/gcc/libgo/go/cmd/go/testdata/script/list_overlay.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go list` package metadata and edge cases for overlay. Embedded fixtures (9) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Test listing with overlays, Overlay in an existing directory, Overlays in a non-existing directory.

## Important APIs/Data Structures
Primary `go` entrypoints: list. Observed assertion primitives: stdout, cmp. Embedded data structures are the inline fixtures such as want-list.txt, go.mod, dir2/h.go, dir3/good.go, dir3/bad.go, overlay.json, and 3 more.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. It then runs 6 `go` invocations centered on list, including 1 expected failures. Each stage is validated with harness checks such as stdout, cmp. The tail of the file embeds 9 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Inline dependencies include fixture files like want-list.txt, go.mod, dir2/h.go, dir3/good.go, dir3/bad.go, overlay.json, and 3 more. Overlay-specific behavior depends on JSON replacement maps and synthetic filesystem views.

## Integration Points
The test integrates with `go list` package loading, metadata formatting, and dependency/error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (want-list.txt),  (go.mod; module m),  (dir2/h.go; package dir2),  (dir3/good.go; package dir3), and 1 more.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Overlay behavior is especially fragile because the logical file tree differs from the on-disk tree and must stay consistent through directory walks. Golden-file and regex assertions can fail after legitimate formatting changes, so maintenance requires keeping diagnostics and metadata shape stable.

## Test/Build Signals
Primary pass signal: the scripted `list` invocations exit with the expected success or failure status. Observable checks come from stdout, cmp assertions emitted by the harness. Fixture-backed comparisons matter as well, because 9 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
