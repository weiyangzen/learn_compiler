# Research: sources/gcc/libgo/go/cmd/go/testdata/script/install_rebuild_gopath.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go install` output placement and rebuild behavior for rebuild gopath. It runs under GOPATH mode. Embedded fixtures (3) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: GOPATH with p1 in d1, p2 in d2, build & install p1, modify p2 - p1 should appear stale.

## Important APIs/Data Structures
Primary `go` entrypoints: install. Important environment switches: GO111MODULE, GOPATH. Filesystem mutators used to shape the scenario: cp. Embedded data structures are the inline fixtures such as $WORK/d1/src/p1/p1.go, $WORK/d2/src/p2/p2.go, $WORK/p2x.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE, GOPATH. Setup and mutation are driven by filesystem steps using cp. It then runs 2 `go` invocations centered on install. The script also includes 2 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 3 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE, GOPATH. Inline dependencies include fixture files like $WORK/d1/src/p1/p1.go, $WORK/d2/src/p2/p2.go, $WORK/p2x.go.

## Integration Points
The test integrates with build/install target selection, cache invalidation, and binary placement rules. It also crosses into the temporary workspace builder that expands inline fixtures like  ($WORK/d1/src/p1/p1.go; package p1; imports p2),  ($WORK/d2/src/p2/p2.go; package p2),  ($WORK/p2x.go; package p2). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Path-root assumptions make the scenario vulnerable to subtle regressions in root detection, cache layout, or binary install location.

## Test/Build Signals
Primary pass signal: the scripted `install` invocations exit with the expected success or failure status. Fixture-backed comparisons matter as well, because 3 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
