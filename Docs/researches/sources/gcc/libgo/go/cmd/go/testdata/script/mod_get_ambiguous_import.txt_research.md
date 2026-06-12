# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_get_ambiguous_import.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode dependency selection and version transitions driven by `go get`. Embedded fixtures (8) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Upgrading example.net/m/p without also upgrading example.net/m, causes the import of package example.net/m/p to be ambiguous..

## Important APIs/Data Structures
Primary `go` entrypoints: list, get. Observed assertion primitives: stdout, stderr, cmp. Filesystem mutators used to shape the scenario: cp. Embedded data structures are the inline fixtures such as go.mod, importer.go, m1/go.mod, m1/p/p.go, m2/go.mod, m2/README.txt, and 2 more.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. Setup and mutation are driven by filesystem steps using cp. It then runs 4 `go` invocations centered on list, get, including 1 expected failures. Each stage is validated with harness checks such as stdout, stderr, cmp. The script also includes 1 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 8 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Inline dependencies include fixture files like go.mod, importer.go, m1/go.mod, m1/p/p.go, m2/go.mod, m2/README.txt, and 2 more.

## Integration Points
The test integrates with the module query resolver, minimal-version-selection logic, and `go.mod` rewrite path. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module example.net/importer),  (importer.go; package importer),  (m1/go.mod; module example.net/m),  (m1/p/p.go; package p), and 1 more.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Golden-file and regex assertions can fail after legitimate formatting changes, so maintenance requires keeping diagnostics and metadata shape stable.

## Test/Build Signals
Primary pass signal: the scripted `list, get` invocations exit with the expected success or failure status. Observable checks come from stdout, stderr, cmp assertions emitted by the harness. Fixture-backed comparisons matter as well, because 8 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
