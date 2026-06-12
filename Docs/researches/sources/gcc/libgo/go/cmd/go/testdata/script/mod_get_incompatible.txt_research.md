# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_get_incompatible.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode dependency selection and version transitions driven by `go get`. It runs under module mode. Embedded fixtures (3) define the minimal file tree that the script loads, builds, edits, or compares.

## Important APIs/Data Structures
Primary `go` entrypoints: get, list. Important environment switches: GO111MODULE. Observed assertion primitives: stdout. Filesystem mutators used to shape the scenario: cp. Embedded data structures are the inline fixtures such as go.mod, go.mod2, x.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by filesystem steps using cp. It then runs 6 `go` invocations centered on get, list. Each stage is validated with harness checks such as stdout. The tail of the file embeds 3 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Inline dependencies include fixture files like go.mod, go.mod2, x.go.

## Integration Points
The test integrates with the module query resolver, minimal-version-selection logic, and `go.mod` rewrite path. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module x),  (go.mod2),  (x.go; package x; imports rsc.io/breaker). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `get, list` invocations exit with the expected success or failure status. Observable checks come from stdout assertions emitted by the harness. Fixture-backed comparisons matter as well, because 3 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
