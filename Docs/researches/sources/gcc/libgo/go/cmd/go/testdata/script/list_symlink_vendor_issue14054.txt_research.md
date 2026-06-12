# Research: sources/gcc/libgo/go/cmd/go/testdata/script/list_symlink_vendor_issue14054.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go list` package metadata and edge cases for symlink vendor issue14054. It runs under GOPATH mode. Embedded fixtures (2) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: All of these should succeed, not die in vendor-handling code..

## Important APIs/Data Structures
Primary `go` entrypoints: list, run, build, install. Important environment switches: GO111MODULE, GOPATH. Harness directives and platform gates: !symlink. Observed assertion primitives: stdout. Filesystem mutators used to shape the scenario: mkdir, cp, symlink. Embedded data structures are the inline fixtures such as p.go, v.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE, GOPATH. Setup and mutation are driven by 1 directory changes plus filesystem steps using mkdir, cp, symlink. It then runs 4 `go` invocations centered on list, run, build, install. Each stage is validated with harness checks such as stdout. The tail of the file embeds 2 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE, GOPATH. Directive tags such as !symlink add platform, network, or short-test constraints. Inline dependencies include fixture files like p.go, v.go.

## Integration Points
The test integrates with `go list` package loading, metadata formatting, and dependency/error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (p.go; package main),  (v.go; package v). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Path-root assumptions make the scenario vulnerable to subtle regressions in root detection, cache layout, or binary install location.

## Test/Build Signals
Primary pass signal: the scripted `list, run, build, install` invocations exit with the expected success or failure status. Observable checks come from stdout assertions emitted by the harness. Fixture-backed comparisons matter as well, because 2 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
