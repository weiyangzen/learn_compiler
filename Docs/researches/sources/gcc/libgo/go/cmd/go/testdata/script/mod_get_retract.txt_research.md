# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_get_retract.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode dependency selection and version transitions driven by `go get`. Embedded fixtures (3) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: 'go get pkg' should not upgrade to a retracted version., 'go get pkg' should not downgrade from a retracted version when no higher, version is available..

## Important APIs/Data Structures
Primary `go` entrypoints: mod edit, get, list. Observed assertion primitives: stdout, stderr. Filesystem mutators used to shape the scenario: cp. Embedded data structures are the inline fixtures such as go.mod.orig, use/use.go, empty/empty.go.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. Setup and mutation are driven by filesystem steps using cp. It then runs 16 `go` invocations centered on mod edit, get, list. Each stage is validated with harness checks such as stdout, stderr. The script also includes 1 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 3 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Inline dependencies include fixture files like go.mod.orig, use/use.go, empty/empty.go.

## Integration Points
The test integrates with the module query resolver, minimal-version-selection logic, and `go.mod` rewrite path. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod.orig),  (use/use.go; package use),  (empty/empty.go; package empty).

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `mod edit, get, list` invocations exit with the expected success or failure status. Observable checks come from stdout, stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 3 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
