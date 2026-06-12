# Research: sources/gcc/libgo/go/cmd/go/testdata/script/list_gomod_in_gopath.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go list` package metadata and edge cases for gomod in gopath. It runs under GOPATH mode. Embedded fixtures (2) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Issue 46119, When a module is inside a GOPATH workspace, Package.Root should be set to, Module.Dir instead of $GOPATH/src..

## Important APIs/Data Structures
Primary `go` entrypoints: list. Important environment switches: GOPATH, GO111MODULE. Observed assertion primitives: stdout. Embedded data structures are the inline fixtures such as $WORK/tmp/src/test/go.mod, $WORK/tmp/src/test/main.go.

## Control Flow
The script starts by pinning the execution environment through GOPATH, GO111MODULE. Setup and mutation are driven by 1 directory changes. It then runs 2 `go` invocations centered on list. Each stage is validated with harness checks such as stdout. The tail of the file embeds 2 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GOPATH, GO111MODULE. Inline dependencies include fixture files like $WORK/tmp/src/test/go.mod, $WORK/tmp/src/test/main.go.

## Integration Points
The test integrates with `go list` package loading, metadata formatting, and dependency/error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  ($WORK/tmp/src/test/go.mod; module test),  ($WORK/tmp/src/test/main.go; package main). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Path-root assumptions make the scenario vulnerable to subtle regressions in root detection, cache layout, or binary install location.

## Test/Build Signals
Primary pass signal: the scripted `list` invocations exit with the expected success or failure status. Observable checks come from stdout assertions emitted by the harness. Fixture-backed comparisons matter as well, because 2 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
