# Research: sources/gcc/libgo/go/cmd/go/testdata/script/link_syso_issue33139.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises linker-stage behavior for syso issue33139. Embedded fixtures (5) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Test that we can use the external linker with a host syso file that is, embedded in a package, that is referenced by a Go assembly function., See issue 33139..

## Important APIs/Data Structures
Primary `go` entrypoints: build. Harness directives and platform gates: !gc, !cgo, linux, ppc64. Embedded data structures are the inline fixtures such as go.mod, syso/objTest.s, syso/pkg.go, syso/src/objTestImpl.c, cmd/main.go.

## Control Flow
The script relies on the default script-harness environment and begins immediately with command execution. It then runs 1 `go` invocations centered on build. The tail of the file embeds 5 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Directive tags such as !gc, !cgo, linux, ppc64 add platform, network, or short-test constraints. Inline dependencies include fixture files like go.mod, syso/objTest.s, syso/pkg.go, syso/src/objTestImpl.c, cmd/main.go.

## Integration Points
The test integrates with the compiler/linker action graph and link step configuration. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module m),  (syso/objTest.s),  (syso/pkg.go; package syso),  (syso/src/objTestImpl.c), and 1 more.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `build` invocations exit with the expected success or failure status. Fixture-backed comparisons matter as well, because 5 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
