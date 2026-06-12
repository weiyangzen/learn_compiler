# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_get_patch.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode dependency selection and version transitions driven by `go get`. Embedded fixtures (12) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: This test examines the behavior of 'go get …@patch', See also mod_upgrade_patch.txt (focused on "-u=patch" specifically), and mod_get_patchmod.txt (focused on module/package ambiguities)..

## Important APIs/Data Structures
Primary `go` entrypoints: get, list. Observed assertion primitives: stderr, cmp, stdout. Filesystem mutators used to shape the scenario: cp. Embedded data structures are the inline fixtures such as go.mod, example.go, a10/go.mod, a10/a.go, a11/go.mod, a11/a.go, and 6 more.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. Setup and mutation are driven by filesystem steps using cp. It then runs 7 `go` invocations centered on get, list, including 3 expected failures. Each stage is validated with harness checks such as stderr, cmp, stdout. The tail of the file embeds 12 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Inline dependencies include fixture files like go.mod, example.go, a10/go.mod, a10/a.go, a11/go.mod, a11/a.go, and 6 more.

## Integration Points
The test integrates with the module query resolver, minimal-version-selection logic, and `go.mod` rewrite path. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module example),  (example.go; package example),  (a10/go.mod; module example.net/a),  (a10/a.go; package a), and 1 more.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Golden-file and regex assertions can fail after legitimate formatting changes, so maintenance requires keeping diagnostics and metadata shape stable.

## Test/Build Signals
Primary pass signal: the scripted `get, list` invocations exit with the expected success or failure status. Observable checks come from stderr, cmp, stdout assertions emitted by the harness. Fixture-backed comparisons matter as well, because 12 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
