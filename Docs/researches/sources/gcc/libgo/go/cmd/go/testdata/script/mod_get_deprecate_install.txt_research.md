# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_get_deprecate_install.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode dependency selection and version transitions driven by `go get`. It runs under module mode. Embedded fixtures (2) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: 'go get' outside a module prints an error., 'go get' inside a module with a non-main package does not print a message., This will stop building in the future, but it's the command we want to use..

## Important APIs/Data Structures
Primary `go` entrypoints: get. Important environment switches: GO111MODULE. Harness directives and platform gates: short. Observed assertion primitives: stderr. Filesystem mutators used to shape the scenario: cp. Embedded data structures are the inline fixtures such as go.mod.orig, main.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by filesystem steps using cp. It then runs 4 `go` invocations centered on get, including 1 expected failures. Each stage is validated with harness checks such as stderr. The script also includes 5 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 2 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Directive tags such as short add platform, network, or short-test constraints. Inline dependencies include fixture files like go.mod.orig, main.go.

## Integration Points
The test integrates with the module query resolver, minimal-version-selection logic, and `go.mod` rewrite path. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod.orig),  (main.go; package main). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Short-test annotations mean some coverage is intentionally skipped in reduced test runs, so regressions may hide until full builders run.

## Test/Build Signals
Primary pass signal: the scripted `get` invocations exit with the expected success or failure status. Observable checks come from stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 2 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
