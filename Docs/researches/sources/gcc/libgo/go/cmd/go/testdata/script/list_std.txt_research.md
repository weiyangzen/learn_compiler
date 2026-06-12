# Research: sources/gcc/libgo/go/cmd/go/testdata/script/list_std.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go list` package metadata and edge cases for std. It runs under GOPATH mode. The inline comments show the author intent: Listing GOROOT should only find standard packages., Standard packages should include cmd, but not cmd/vendor., In GOPATH mode, packages vendored into GOROOT should be reported as standard..

## Important APIs/Data Structures
Primary `go` entrypoints: list. Important environment switches: GO111MODULE. Harness directives and platform gates: !gc, short. Observed assertion primitives: stdout.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by 1 directory changes. It then runs 4 `go` invocations centered on list. Each stage is validated with harness checks such as stdout. The script also includes 4 non-`go` negative checks to confirm failure paths outside the command runner.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Directive tags such as !gc, short add platform, network, or short-test constraints.

## Integration Points
The test integrates with `go list` package loading, metadata formatting, and dependency/error reporting. Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Short-test annotations mean some coverage is intentionally skipped in reduced test runs, so regressions may hide until full builders run.

## Test/Build Signals
Primary pass signal: the scripted `list` invocations exit with the expected success or failure status. Observable checks come from stdout assertions emitted by the harness. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
