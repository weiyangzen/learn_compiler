# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_gobuild_import.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode behavior around gobuild import. It explicitly toggles between module mode and GOPATH mode to compare behavior. Embedded fixtures (8) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: go/build's Import should find modules by invoking the go command, GO111MODULE=off, GO111MODULE=auto in GOPATH/src.

## Important APIs/Data Structures
Primary `go` entrypoints: build. Important environment switches: GO111MODULE. Harness directives and platform gates: short. Observed assertion primitives: stdout, stderr. Embedded data structures are the inline fixtures such as go.mod, z.go, w/w1.go, i/i.go, testimport/x.go, testfindonly/x.go, and 2 more.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by 4 directory changes. It then runs 1 `go` invocations centered on build. Each stage is validated with harness checks such as stdout, stderr. The script also includes 4 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 8 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Directive tags such as short add platform, network, or short-test constraints. External executables or built artifacts invoked directly include $WORK/testimport$GOEXE, $WORK/testfindonly$GOEXE. Inline dependencies include fixture files like go.mod, z.go, w/w1.go, i/i.go, testimport/x.go, testfindonly/x.go, and 2 more.

## Integration Points
The test integrates with module-mode package loading, graph construction, and the relevant `go mod` subcommand path. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module gobuild.example.com/x/y/z),  (z.go; package z),  (w/w1.go; package w),  (i/i.go; package i), and 1 more. Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Short-test annotations mean some coverage is intentionally skipped in reduced test runs, so regressions may hide until full builders run.

## Test/Build Signals
Primary pass signal: the scripted `build` invocations exit with the expected success or failure status. Observable checks come from stdout, stderr assertions emitted by the harness. Executable validation is present via direct `exec` calls such as $WORK/testimport$GOEXE, $WORK/testfindonly$GOEXE. Fixture-backed comparisons matter as well, because 8 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
