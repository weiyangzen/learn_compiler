# Research: sources/gcc/libgo/go/cmd/go/testdata/script/list_split_main.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go list` package metadata and edge cases for split main. It runs under GOPATH mode. Embedded fixtures (3) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: This test checks that a "main" package with an external test package, is recompiled only once., Verifies golang.org/issue/34321..

## Important APIs/Data Structures
Primary `go` entrypoints: list. Important environment switches: GO111MODULE. Observed assertion primitives: cmp. Embedded data structures are the inline fixtures such as $GOPATH/src/pkg/pkg.go, $GOPATH/src/pkg/pkg_test.go, want.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. It then runs 1 `go` invocations centered on list. Each stage is validated with harness checks such as cmp. The tail of the file embeds 3 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Inline dependencies include fixture files like $GOPATH/src/pkg/pkg.go, $GOPATH/src/pkg/pkg_test.go, want.

## Integration Points
The test integrates with `go list` package loading, metadata formatting, and dependency/error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  ($GOPATH/src/pkg/pkg.go; package main),  ($GOPATH/src/pkg/pkg_test.go; package main; imports testing),  (want). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Golden-file and regex assertions can fail after legitimate formatting changes, so maintenance requires keeping diagnostics and metadata shape stable.

## Test/Build Signals
Primary pass signal: the scripted `list` invocations exit with the expected success or failure status. Observable checks come from cmp assertions emitted by the harness. Fixture-backed comparisons matter as well, because 3 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
