# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_ambiguous_import.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode behavior around ambiguous import. It runs under module mode. Embedded fixtures (8) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: An import provided by two different modules should be flagged as an error., However, it should not be an error if that import is unused., An import provided by both the main module and the vendor directory.

## Important APIs/Data Structures
Primary `go` entrypoints: build. Important environment switches: GO111MODULE. Observed assertion primitives: stderr. Filesystem mutators used to shape the scenario: mkdir, cp. Embedded data structures are the inline fixtures such as $WORK/go.mod, $WORK/importx/importx.go, $WORK/importy/importy.go, $WORK/a/go.mod, $WORK/a/x/x.go, $WORK/a/y/y.go, and 2 more.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by 1 directory changes plus filesystem steps using mkdir, cp. It then runs 4 `go` invocations centered on build, including 2 expected failures. Each stage is validated with harness checks such as stderr. The tail of the file embeds 8 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Inline dependencies include fixture files like $WORK/go.mod, $WORK/importx/importx.go, $WORK/importy/importy.go, $WORK/a/go.mod, $WORK/a/x/x.go, $WORK/a/y/y.go, and 2 more.

## Integration Points
The test integrates with module-mode package loading, graph construction, and the relevant `go mod` subcommand path. It also crosses into the temporary workspace builder that expands inline fixtures like  ($WORK/go.mod; module example.com/m),  ($WORK/importx/importx.go; package importx),  ($WORK/importy/importy.go; package importy),  ($WORK/a/go.mod; module example.com/a), and 1 more. Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `build` invocations exit with the expected success or failure status. Observable checks come from stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 8 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
