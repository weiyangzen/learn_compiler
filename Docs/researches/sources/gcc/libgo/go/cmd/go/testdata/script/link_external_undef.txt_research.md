# Research: sources/gcc/libgo/go/cmd/go/testdata/script/link_external_undef.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises linker-stage behavior for external undef. Embedded fixtures (3) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Test case for issue 47993, in which the linker crashes, on a bad input instead of issuing an error and exiting., This test requires external linking, so use cgo as a proxy.

## Important APIs/Data Structures
Primary `go` entrypoints: build. Harness directives and platform gates: !cgo, !gccgo, gccgo. Observed assertion primitives: stderr. Embedded data structures are the inline fixtures such as go.mod, main.go, main.s.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. It then runs 1 `go` invocations centered on build, including 1 expected failures. Each stage is validated with harness checks such as stderr. The script also includes 1 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 3 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Directive tags such as !cgo, !gccgo, gccgo add platform, network, or short-test constraints. Inline dependencies include fixture files like go.mod, main.go, main.s.

## Integration Points
The test integrates with the compiler/linker action graph and link step configuration. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module issue47993),  (main.go; package main),  (main.s).

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `build` invocations exit with the expected success or failure status. Observable checks come from stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 3 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
