# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_get_deprecated.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode dependency selection and version transitions driven by `go get`. Embedded fixtures (7) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: 'go get pkg' should not show a deprecation message for an unrelated module., 'go get pkg' should show a deprecation message for the module providing pkg., 'go get pkg' should show a deprecation message for a module providing.

## Important APIs/Data Structures
Primary `go` entrypoints: get. Observed assertion primitives: stderr. Embedded data structures are the inline fixtures such as go.mod, use/nothing/nothing.go, use/a/a.go, use/b/b.go, use/undeprecated/undeprecated.go, local/go.mod, and 1 more.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. It then runs 8 `go` invocations centered on get. Each stage is validated with harness checks such as stderr. The script also includes 4 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 7 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Inline dependencies include fixture files like go.mod, use/nothing/nothing.go, use/a/a.go, use/b/b.go, use/undeprecated/undeprecated.go, local/go.mod, and 1 more.

## Integration Points
The test integrates with the module query resolver, minimal-version-selection logic, and `go.mod` rewrite path. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module m),  (use/nothing/nothing.go; package nothing),  (use/a/a.go; package a),  (use/b/b.go; package b), and 1 more.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `get` invocations exit with the expected success or failure status. Observable checks come from stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 7 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
