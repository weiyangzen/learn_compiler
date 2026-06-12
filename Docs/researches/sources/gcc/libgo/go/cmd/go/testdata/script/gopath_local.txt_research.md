# Research: sources/gcc/libgo/go/cmd/go/testdata/script/gopath_local.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises GOPATH-mode package resolution and filesystem layout for local. It runs under GOPATH mode. Embedded fixtures (6) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Imports should be resolved relative to the source file., Ignored files should be able to import the package built from, non-ignored files in the same directory..

## Important APIs/Data Structures
Primary `go` entrypoints: build, install. Important environment switches: GO111MODULE, BAD_DIR_NAME. Harness directives and platform gates: short, windows. Observed assertion primitives: stdout, stderr. Filesystem mutators used to shape the scenario: mkdir, cp. Embedded data structures are the inline fixtures such as testdata/local/easy.go, testdata/local/easysub/easysub.go, testdata/local/easysub/main.go, testdata/local/hard.go, testdata/local/sub/sub.go, testdata/local/sub/sub/subsub.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE, BAD_DIR_NAME. Setup and mutation are driven by filesystem steps using mkdir, cp. It then runs 8 `go` invocations centered on build, install, including 2 expected failures. Each stage is validated with harness checks such as stdout, stderr. The tail of the file embeds 6 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE, BAD_DIR_NAME. Directive tags such as short, windows add platform, network, or short-test constraints. External executables or built artifacts invoked directly include ./easy$GOEXE, ./easysub$GOEXE, ./hard$GOEXE. Inline dependencies include fixture files like testdata/local/easy.go, testdata/local/easysub/easysub.go, testdata/local/easysub/main.go, testdata/local/hard.go, testdata/local/sub/sub.go, testdata/local/sub/sub/subsub.go.

## Integration Points
The test integrates with GOPATH package discovery, import resolution, and load error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (testdata/local/easy.go; package main; imports ./easysub),  (testdata/local/easysub/easysub.go; package easysub; imports fmt),  (testdata/local/easysub/main.go; package main; imports .),  (testdata/local/hard.go; package main; imports ./sub), and 1 more. Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Platform gates indicate path, executable, or filesystem semantics that can regress differently across operating systems. Short-test annotations mean some coverage is intentionally skipped in reduced test runs, so regressions may hide until full builders run.

## Test/Build Signals
Primary pass signal: the scripted `build, install` invocations exit with the expected success or failure status. Observable checks come from stdout, stderr assertions emitted by the harness. Executable validation is present via direct `exec` calls such as ./easy$GOEXE, ./easysub$GOEXE, ./hard$GOEXE. Fixture-backed comparisons matter as well, because 6 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
