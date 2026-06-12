# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_get_ambiguous_pkg.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode dependency selection and version transitions driven by `go get`. Embedded fixtures (1) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Both example.net/ambiguous v0.1.0 and example.net/ambiguous/pkg v0.1.0 exist., 'go mod tidy' would arbitrarily choose the one with the longer path,, but 'go mod tidy' also arbitrarily chooses the latest version..

## Important APIs/Data Structures
Primary `go` entrypoints: get, list, mod edit. Observed assertion primitives: stdout. Filesystem mutators used to shape the scenario: cp. Embedded data structures are the inline fixtures such as go.mod.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. Setup and mutation are driven by filesystem steps using cp. It then runs 18 `go` invocations centered on get, list, mod edit. Each stage is validated with harness checks such as stdout. The script also includes 6 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 1 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Inline dependencies include fixture files like go.mod.

## Integration Points
The test integrates with the module query resolver, minimal-version-selection logic, and `go.mod` rewrite path. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module test).

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `get, list, mod edit` invocations exit with the expected success or failure status. Observable checks come from stdout assertions emitted by the harness. Fixture-backed comparisons matter as well, because 1 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
