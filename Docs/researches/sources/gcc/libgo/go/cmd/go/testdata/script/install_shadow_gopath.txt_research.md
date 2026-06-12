# Research: sources/gcc/libgo/go/cmd/go/testdata/script/install_shadow_gopath.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go install` output placement and rebuild behavior for shadow gopath. It runs under GOPATH mode. Embedded fixtures (1) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Tests Issue #3562, go get foo.io (not foo.io/subdir) was not working consistently..

## Important APIs/Data Structures
Primary `go` entrypoints: install. Important environment switches: GO111MODULE, GOPATH. Harness directives and platform gates: !net. Observed assertion primitives: stderr. Filesystem mutators used to shape the scenario: mkdir, cp. Embedded data structures are the inline fixtures such as main.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE, GOPATH. Setup and mutation are driven by 1 directory changes plus filesystem steps using mkdir, cp. It then runs 1 `go` invocations centered on install, including 1 expected failures. Each stage is validated with harness checks such as stderr. The tail of the file embeds 1 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE, GOPATH. Directive tags such as !net add platform, network, or short-test constraints. Inline dependencies include fixture files like main.go.

## Integration Points
The test integrates with build/install target selection, cache invalidation, and binary placement rules. It also crosses into the temporary workspace builder that expands inline fixtures like  (main.go; package main). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Path-root assumptions make the scenario vulnerable to subtle regressions in root detection, cache layout, or binary install location.

## Test/Build Signals
Primary pass signal: the scripted `install` invocations exit with the expected success or failure status. Observable checks come from stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 1 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
