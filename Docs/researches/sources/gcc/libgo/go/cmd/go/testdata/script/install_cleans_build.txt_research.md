# Research: sources/gcc/libgo/go/cmd/go/testdata/script/install_cleans_build.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go install` output placement and rebuild behavior for cleans build. It runs under GOPATH mode. Embedded fixtures (1) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: 'go install' with no arguments should clean up after go build, 'go install mycmd' does not clean up, even in the mycmd directory, 'go install mycmd' should not clean up in an unrelated current directory either.

## Important APIs/Data Structures
Primary `go` entrypoints: build, install. Important environment switches: GO111MODULE. Harness directives and platform gates: short. Observed assertion primitives: exists. Filesystem mutators used to shape the scenario: cp. Embedded data structures are the inline fixtures such as mycmd/main.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by 2 directory changes plus filesystem steps using cp. It then runs 5 `go` invocations centered on build, install. Each stage is validated with harness checks such as exists. The tail of the file embeds 1 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Directive tags such as short add platform, network, or short-test constraints. Inline dependencies include fixture files like mycmd/main.go.

## Integration Points
The test integrates with build/install target selection, cache invalidation, and binary placement rules. It also crosses into the temporary workspace builder that expands inline fixtures like  (mycmd/main.go; package main). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Short-test annotations mean some coverage is intentionally skipped in reduced test runs, so regressions may hide until full builders run.

## Test/Build Signals
Primary pass signal: the scripted `build, install` invocations exit with the expected success or failure status. Observable checks come from exists assertions emitted by the harness. Fixture-backed comparisons matter as well, because 1 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
