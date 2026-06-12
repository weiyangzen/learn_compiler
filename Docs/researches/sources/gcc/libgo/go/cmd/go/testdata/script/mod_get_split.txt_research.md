# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_get_split.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode dependency selection and version transitions driven by `go get`. Embedded fixtures (10) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: 'go get' on a package already provided by the build list should update, the module already in the build list, not fail with an ambiguous import error., We should get the same behavior if we use a pattern that matches only that package..

## Important APIs/Data Structures
Primary `go` entrypoints: get, list. Observed assertion primitives: stdout, stderr, cmp. Filesystem mutators used to shape the scenario: cp. Embedded data structures are the inline fixtures such as go.mod, split.1/go.mod, split.2/go.mod, split.2/nested/nested.go, split.3/go.mod, nested.0/go.mod, and 4 more.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. Setup and mutation are driven by filesystem steps using cp. It then runs 20 `go` invocations centered on get, list, including 2 expected failures. Each stage is validated with harness checks such as stdout, stderr, cmp. The script also includes 4 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 10 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Inline dependencies include fixture files like go.mod, split.1/go.mod, split.2/go.mod, split.2/nested/nested.go, split.3/go.mod, nested.0/go.mod, and 4 more.

## Integration Points
The test integrates with the module query resolver, minimal-version-selection logic, and `go.mod` rewrite path. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module m),  (split.1/go.mod; module example.net/split),  (split.2/go.mod; module example.net/split),  (split.2/nested/nested.go; package nested), and 1 more.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Golden-file and regex assertions can fail after legitimate formatting changes, so maintenance requires keeping diagnostics and metadata shape stable.

## Test/Build Signals
Primary pass signal: the scripted `get, list` invocations exit with the expected success or failure status. Observable checks come from stdout, stderr, cmp assertions emitted by the harness. Fixture-backed comparisons matter as well, because 10 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
