# Research: sources/gcc/libgo/go/cmd/go/testdata/script/list_bad_import.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises `go list` package metadata and edge cases for bad import. It runs under GOPATH mode. Embedded fixtures (3) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: This test matches mod_list_bad_import, but in GOPATH mode., Please keep them in sync., Without -e, listing an otherwise-valid package with an unsatisfied direct import should fail..

## Important APIs/Data Structures
Primary `go` entrypoints: list. Important environment switches: GO111MODULE. Harness directives and platform gates: short. Observed assertion primitives: stdout, stderr. Embedded data structures are the inline fixtures such as example.com/direct/direct.go, example.com/indirect/indirect.go, example.com/notfound/README.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by 1 directory changes. It then runs 9 `go` invocations centered on list, including 3 expected failures. Each stage is validated with harness checks such as stdout, stderr. The script also includes 5 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 3 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Directive tags such as short add platform, network, or short-test constraints. Inline dependencies include fixture files like example.com/direct/direct.go, example.com/indirect/indirect.go, example.com/notfound/README.

## Integration Points
The test integrates with `go list` package loading, metadata formatting, and dependency/error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (example.com/direct/direct.go; package direct),  (example.com/indirect/indirect.go; package indirect),  (example.com/notfound/README). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Short-test annotations mean some coverage is intentionally skipped in reduced test runs, so regressions may hide until full builders run.

## Test/Build Signals
Primary pass signal: the scripted `list` invocations exit with the expected success or failure status. Observable checks come from stdout, stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 3 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
