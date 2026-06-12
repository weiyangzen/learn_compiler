# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_dot.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode behavior around dot. It runs under module mode. Embedded fixtures (15) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: golang.org/issue/32917 and golang.org/issue/28459: 'go build' and 'go test', in an empty directory should refer to the path '.' and should not attempt, to resolve an external module..

## Important APIs/Data Structures
Primary `go` entrypoints: get, list. Important environment switches: GO111MODULE. Harness directives and platform gates: !gccgo. Observed assertion primitives: stderr, stdout. Embedded data structures are the inline fixtures such as dir/go.mod, dir/subdir/README, dir/othermodule/go.mod, dir/othermodule/om.go, dir/testdata/td.go, dir/vendor/modules.txt, and 9 more.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by 5 directory changes. It then runs 23 `go` invocations centered on get, list, including 18 expected failures. Each stage is validated with harness checks such as stderr, stdout. The script also includes 6 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 15 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Directive tags such as !gccgo add platform, network, or short-test constraints. Inline dependencies include fixture files like dir/go.mod, dir/subdir/README, dir/othermodule/go.mod, dir/othermodule/om.go, dir/testdata/td.go, dir/vendor/modules.txt, and 9 more.

## Integration Points
The test integrates with module-mode package loading, graph construction, and the relevant `go mod` subcommand path. It also crosses into the temporary workspace builder that expands inline fixtures like  (dir/go.mod; module example.com),  (dir/subdir/README),  (dir/othermodule/go.mod; module example.com/othermodule),  (dir/othermodule/om.go; package othermodule), and 1 more. Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `get, list` invocations exit with the expected success or failure status. Observable checks come from stderr, stdout assertions emitted by the harness. Fixture-backed comparisons matter as well, because 15 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
