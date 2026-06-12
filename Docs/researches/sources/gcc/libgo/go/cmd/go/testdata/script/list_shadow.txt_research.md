# Research: sources/gcc/libgo/go/cmd/go/testdata/script/list_shadow.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go list` package metadata and edge cases for shadow. It runs under GOPATH mode. Embedded fixtures (3) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: The math in root1 is not "math" because the standard math is., The foo in root1 is "foo"., The foo in root2 is not "foo" because the foo in root1 got there first..

## Important APIs/Data Structures
Primary `go` entrypoints: list, install. Important environment switches: GO111MODULE, GOPATH. Harness directives and platform gates: gccgo. Observed assertion primitives: stdout, stderr. Embedded data structures are the inline fixtures such as shadow/root1/src/foo/foo.go, shadow/root1/src/math/math.go, shadow/root2/src/foo/foo.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE, GOPATH. It then runs 4 `go` invocations centered on list, install, including 1 expected failures. Each stage is validated with harness checks such as stdout, stderr. The tail of the file embeds 3 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE, GOPATH. Directive tags such as gccgo add platform, network, or short-test constraints. Inline dependencies include fixture files like shadow/root1/src/foo/foo.go, shadow/root1/src/math/math.go, shadow/root2/src/foo/foo.go.

## Integration Points
The test integrates with `go list` package loading, metadata formatting, and dependency/error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (shadow/root1/src/foo/foo.go; package foo),  (shadow/root1/src/math/math.go; package math),  (shadow/root2/src/foo/foo.go; package foo). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Path-root assumptions make the scenario vulnerable to subtle regressions in root detection, cache layout, or binary install location.

## Test/Build Signals
Primary pass signal: the scripted `list, install` invocations exit with the expected success or failure status. Observable checks come from stdout, stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 3 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
