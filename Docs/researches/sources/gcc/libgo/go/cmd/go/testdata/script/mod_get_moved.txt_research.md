# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_get_moved.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode dependency selection and version transitions driven by `go get`. It runs under module mode. The inline comments show the author intent: A 'go get' that worked at a previous version should continue to work at that version,, even if the package was subsequently moved into a submodule., A 'go get' that simultaneously upgrades away conflicting package defitions is not ambiguous..

## Important APIs/Data Structures
Primary `go` entrypoints: mod init, get, list. Important environment switches: GO111MODULE. Harness directives and platform gates: short. Observed assertion primitives: stdout. Filesystem mutators used to shape the scenario: rm.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by filesystem steps using rm. It then runs 14 `go` invocations centered on mod init, get, list. Each stage is validated with harness checks such as stdout.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Directive tags such as short add platform, network, or short-test constraints.

## Integration Points
The test integrates with the module query resolver, minimal-version-selection logic, and `go.mod` rewrite path. Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Short-test annotations mean some coverage is intentionally skipped in reduced test runs, so regressions may hide until full builders run.

## Test/Build Signals
Primary pass signal: the scripted `mod init, get, list` invocations exit with the expected success or failure status. Observable checks come from stdout assertions emitted by the harness. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
