# Research: sources/gcc/libgo/go/cmd/go/testdata/script/gopath_moved_repo.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises GOPATH-mode package resolution and filesystem layout for moved repo. It runs under GOPATH mode. Embedded fixtures (1) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Test that 'go get -u' reports packages whose VCS configurations do not, match their import paths., We need to execute a custom Go program to break the config files..

## Important APIs/Data Structures
Primary `go` entrypoints: build, get. Important environment switches: GO111MODULE, GIT_ASKPASS. Harness directives and platform gates: !net, short, exec:git, exec:hg. Observed assertion primitives: stderr. Embedded data structures are the inline fixtures such as replace/replace.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE, GIT_ASKPASS. It then runs 9 `go` invocations centered on build, get, including 4 expected failures. Each stage is validated with harness checks such as stderr. The tail of the file embeds 1 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE, GIT_ASKPASS. Directive tags such as !net, short, exec:git, exec:hg add platform, network, or short-test constraints. External executables or built artifacts invoked directly include ./replace.exe. Inline dependencies include fixture files like replace/replace.go.

## Integration Points
The test integrates with GOPATH package discovery, import resolution, and load error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (replace/replace.go; package main). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Short-test annotations mean some coverage is intentionally skipped in reduced test runs, so regressions may hide until full builders run.

## Test/Build Signals
Primary pass signal: the scripted `build, get` invocations exit with the expected success or failure status. Observable checks come from stderr assertions emitted by the harness. Executable validation is present via direct `exec` calls such as ./replace.exe. Fixture-backed comparisons matter as well, because 1 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
