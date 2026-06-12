# Research: sources/gcc/libgo/go/cmd/go/testdata/script/import_main.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises package import validation for main. It runs under GOPATH mode. Embedded fixtures (11) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Test that you cannot import a main package., See golang.org/issue/4210 and golang.org/issue/17475., Importing package main from that package main's test should work..

## Important APIs/Data Structures
Primary `go` entrypoints: build, test. Important environment switches: GO111MODULE. Harness directives and platform gates: short. Observed assertion primitives: stderr. Embedded data structures are the inline fixtures such as x/main.go, x/main_test.go, p1/p.go, p2/p.go, p2/p_test.go, p3/p.go, and 5 more.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by 1 directory changes. It then runs 11 `go` invocations centered on build, test, including 5 expected failures. Each stage is validated with harness checks such as stderr. The tail of the file embeds 11 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Directive tags such as short add platform, network, or short-test constraints. Inline dependencies include fixture files like x/main.go, x/main_test.go, p1/p.go, p2/p.go, p2/p_test.go, p3/p.go, and 5 more.

## Integration Points
The test integrates with GOPATH package discovery, import resolution, and load error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (x/main.go; package main),  (x/main_test.go; package main_test),  (p1/p.go; package p1),  (p2/p.go; package p2), and 1 more. Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Short-test annotations mean some coverage is intentionally skipped in reduced test runs, so regressions may hide until full builders run.

## Test/Build Signals
Primary pass signal: the scripted `build, test` invocations exit with the expected success or failure status. Observable checks come from stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 11 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
