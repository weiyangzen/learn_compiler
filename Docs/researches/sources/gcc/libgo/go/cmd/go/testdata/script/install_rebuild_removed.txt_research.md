# Research: sources/gcc/libgo/go/cmd/go/testdata/script/install_rebuild_removed.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go install` output placement and rebuild behavior for rebuild removed. It runs under GOPATH mode. Embedded fixtures (6) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: go command should detect package staleness as source file set changes, z.go was not compiled; removing it should NOT make mypkg stale, y.go was compiled; removing it should make mypkg stale.

## Important APIs/Data Structures
Primary `go` entrypoints: install. Important environment switches: GO111MODULE. Filesystem mutators used to shape the scenario: rm. Embedded data structures are the inline fixtures such as mypkg/x.go, mypkg/y.go, mypkg/z.go, mycmd/x.go, mycmd/y.go, mycmd/z.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by filesystem steps using rm. It then runs 2 `go` invocations centered on install. The script also includes 4 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 6 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Inline dependencies include fixture files like mypkg/x.go, mypkg/y.go, mypkg/z.go, mycmd/x.go, mycmd/y.go, mycmd/z.go.

## Integration Points
The test integrates with build/install target selection, cache invalidation, and binary placement rules. It also crosses into the temporary workspace builder that expands inline fixtures like  (mypkg/x.go; package mypkg),  (mypkg/y.go; package mypkg),  (mypkg/z.go; package mypkg),  (mycmd/x.go; package main), and 1 more. Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `install` invocations exit with the expected success or failure status. Fixture-backed comparisons matter as well, because 6 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
