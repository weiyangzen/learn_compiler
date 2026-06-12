# Research: sources/gcc/libgo/go/cmd/go/testdata/script/list_symlink.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go list` package metadata and edge cases for symlink. It runs under GOPATH mode. Embedded fixtures (1) define the minimal file tree that the script loads, builds, edits, or compares.

## Important APIs/Data Structures
Primary `go` entrypoints: list. Important environment switches: GO111MODULE, GOPATH. Harness directives and platform gates: !symlink. Observed assertion primitives: stdout. Filesystem mutators used to shape the scenario: mkdir, symlink, cp. Embedded data structures are the inline fixtures such as p.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE, GOPATH. Setup and mutation are driven by filesystem steps using mkdir, symlink, cp. It then runs 1 `go` invocations centered on list. Each stage is validated with harness checks such as stdout. The tail of the file embeds 1 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE, GOPATH. Directive tags such as !symlink add platform, network, or short-test constraints. Inline dependencies include fixture files like p.go.

## Integration Points
The test integrates with `go list` package loading, metadata formatting, and dependency/error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (p.go; package p). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Path-root assumptions make the scenario vulnerable to subtle regressions in root detection, cache layout, or binary install location.

## Test/Build Signals
Primary pass signal: the scripted `list` invocations exit with the expected success or failure status. Observable checks come from stdout assertions emitted by the harness. Fixture-backed comparisons matter as well, because 1 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
