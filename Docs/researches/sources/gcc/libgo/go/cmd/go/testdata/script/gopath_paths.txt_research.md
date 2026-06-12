# Research: sources/gcc/libgo/go/cmd/go/testdata/script/gopath_paths.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises GOPATH-mode package resolution and filesystem layout for paths. It runs under GOPATH mode. Embedded fixtures (1) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Regression test for GOPATH validation in GOPATH mode., The literal path '.' in GOPATH should be rejected., It should still be rejected if the requested package can be.

## Important APIs/Data Structures
Primary `go` entrypoints: build, install. Important environment switches: GO111MODULE, ORIG_GOPATH, GOPATH. Harness directives and platform gates: short. Observed assertion primitives: stderr, stdout, exists. Embedded data structures are the inline fixtures such as go-cmd-test/helloworld.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE, ORIG_GOPATH, GOPATH. Setup and mutation are driven by 1 directory changes. It then runs 5 `go` invocations centered on build, install, including 4 expected failures. Each stage is validated with harness checks such as stderr, stdout, exists. The tail of the file embeds 1 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE, ORIG_GOPATH, GOPATH. Directive tags such as short add platform, network, or short-test constraints. Inline dependencies include fixture files like go-cmd-test/helloworld.go.

## Integration Points
The test integrates with GOPATH package discovery, import resolution, and load error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (go-cmd-test/helloworld.go; package main). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Short-test annotations mean some coverage is intentionally skipped in reduced test runs, so regressions may hide until full builders run. Path-root assumptions make the scenario vulnerable to subtle regressions in root detection, cache layout, or binary install location.

## Test/Build Signals
Primary pass signal: the scripted `build, install` invocations exit with the expected success or failure status. Observable checks come from stderr, stdout, exists assertions emitted by the harness. Fixture-backed comparisons matter as well, because 1 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
