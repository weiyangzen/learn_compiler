# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_empty_err.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode behavior around empty err. It runs under module mode. Embedded fixtures (5) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: This test checks error messages for non-existent packages in module mode., Veries golang.org/issue/35414, use 'go build -n' because 'go list' reports no error..

## Important APIs/Data Structures
Primary `go` entrypoints: list, build. Important environment switches: GO111MODULE. Observed assertion primitives: stdout, stderr. Embedded data structures are the inline fixtures such as $WORK/go.mod, $WORK/empty/empty.txt, $WORK/exclude/exclude.go, $WORK/testonly/testonly_test.go, $WORK/excluded-stdout.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by 1 directory changes. It then runs 5 `go` invocations centered on list, build, including 1 expected failures. Each stage is validated with harness checks such as stdout, stderr. The tail of the file embeds 5 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Inline dependencies include fixture files like $WORK/go.mod, $WORK/empty/empty.txt, $WORK/exclude/exclude.go, $WORK/testonly/testonly_test.go, $WORK/excluded-stdout.

## Integration Points
The test integrates with module-mode package loading, graph construction, and the relevant `go mod` subcommand path. It also crosses into the temporary workspace builder that expands inline fixtures like  ($WORK/go.mod; module example.com/m),  ($WORK/empty/empty.txt),  ($WORK/exclude/exclude.go; package exclude),  ($WORK/testonly/testonly_test.go; package testonly_test), and 1 more. Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `list, build` invocations exit with the expected success or failure status. Observable checks come from stdout, stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 5 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
