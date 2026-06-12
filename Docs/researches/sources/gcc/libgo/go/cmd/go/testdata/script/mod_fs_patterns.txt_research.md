# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_fs_patterns.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode behavior around fs patterns. It runs under module mode. Embedded fixtures (12) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: File system pattern searches should skip sub-modules and vendor directories., all packages, path pattern.

## Important APIs/Data Structures
Primary `go` entrypoints: list, build. Important environment switches: GO111MODULE. Observed assertion primitives: stdout, stderr. Embedded data structures are the inline fixtures such as x/go.mod, x/x.go, x/vendor/v/v.go, x/vendor/v.go, x/y/y.go, x/y/z/go.mod, and 6 more.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by 3 directory changes. It then runs 11 `go` invocations centered on list, build, including 6 expected failures. Each stage is validated with harness checks such as stdout, stderr. The script also includes 8 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 12 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Inline dependencies include fixture files like x/go.mod, x/x.go, x/vendor/v/v.go, x/vendor/v.go, x/y/y.go, x/y/z/go.mod, and 6 more.

## Integration Points
The test integrates with module-mode package loading, graph construction, and the relevant `go mod` subcommand path. It also crosses into the temporary workspace builder that expands inline fixtures like  (x/go.mod; module m),  (x/x.go; package x),  (x/vendor/v/v.go; package v),  (x/vendor/v.go; package main), and 1 more. Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `list, build` invocations exit with the expected success or failure status. Observable checks come from stdout, stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 12 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
