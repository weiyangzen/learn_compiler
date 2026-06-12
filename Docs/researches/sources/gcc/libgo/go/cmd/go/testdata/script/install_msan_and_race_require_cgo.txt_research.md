# Research: sources/gcc/libgo/go/cmd/go/testdata/script/install_msan_and_race_require_cgo.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go install` output placement and rebuild behavior for msan and race require cgo. Embedded fixtures (1) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Tests Issue #21895.

## Important APIs/Data Structures
Primary `go` entrypoints: install. Important environment switches: CGO_ENABLED. Harness directives and platform gates: race, msan, asan. Observed assertion primitives: stderr. Embedded data structures are the inline fixtures such as triv.go.

## Control Flow
The script starts by pinning the execution environment through CGO_ENABLED. It then runs 3 `go` invocations centered on install, including 3 expected failures. Each stage is validated with harness checks such as stderr. The script also includes 3 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 1 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including CGO_ENABLED. Directive tags such as race, msan, asan add platform, network, or short-test constraints. Inline dependencies include fixture files like triv.go.

## Integration Points
The test integrates with build/install target selection, cache invalidation, and binary placement rules. It also crosses into the temporary workspace builder that expands inline fixtures like  (triv.go; package main).

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `install` invocations exit with the expected success or failure status. Observable checks come from stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 1 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
