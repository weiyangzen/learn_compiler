# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_alt_goroot.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode behavior around alt goroot. It runs under module mode. Embedded fixtures (3) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: If the working directory is a different GOROOT, then the 'std' module should be, treated as an ordinary module (with an ordinary module prefix)., It should not override packages in GOROOT, but should not fail the command..

## Important APIs/Data Structures
Primary `go` entrypoints: list. Important environment switches: GO111MODULE. Observed assertion primitives: stdout. Embedded data structures are the inline fixtures such as go.mod, bytes/bytes.go, bytes/modified/modified.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. It then runs 1 `go` invocations centered on list. Each stage is validated with harness checks such as stdout. The tail of the file embeds 3 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Inline dependencies include fixture files like go.mod, bytes/bytes.go, bytes/modified/modified.go.

## Integration Points
The test integrates with module-mode package loading, graph construction, and the relevant `go mod` subcommand path. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module std),  (bytes/bytes.go; package bytes),  (bytes/modified/modified.go; package modified). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `list` invocations exit with the expected success or failure status. Observable checks come from stdout assertions emitted by the harness. Fixture-backed comparisons matter as well, because 3 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
