# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_get_missing_ziphash.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises module-mode dependency selection and version transitions driven by `go get`. Embedded fixtures (4) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Test that if the module cache contains an extracted source directory but not, a ziphash, 'go build' complains about a missing sum, and 'go get' adds, the sum. Verifies #44749..

## Important APIs/Data Structures
Primary `go` entrypoints: build, get. Important environment switches: GOPROXY, GOSUMDB. Observed assertion primitives: stderr, cmp. Filesystem mutators used to shape the scenario: cp, rm. Embedded data structures are the inline fixtures such as go.mod, go.sum.tidy, go.sum.bug, use.go.

## Control Flow
The script starts by pinning the execution environment through GOPROXY, GOSUMDB. Setup and mutation are driven by filesystem steps using cp, rm. It then runs 7 `go` invocations centered on build, get, including 2 expected failures. Each stage is validated with harness checks such as stderr, cmp. The tail of the file embeds 4 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GOPROXY, GOSUMDB. Inline dependencies include fixture files like go.mod, go.sum.tidy, go.sum.bug, use.go. The scenario also depends on repository/proxy policy surfaces rather than only local package loading.

## Integration Points
The test integrates with the module query resolver, minimal-version-selection logic, and `go.mod` rewrite path. It also crosses into the temporary workspace builder that expands inline fixtures like  (go.mod; module use),  (go.sum.tidy),  (go.sum.bug),  (use.go; package use). Repository and trust configuration connects the script to proxy fetching, checksum policy, and VCS backends.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments. Network, proxy, or VCS policy assumptions can make failures nondeterministic if defaults or remote behaviors drift. Golden-file and regex assertions can fail after legitimate formatting changes, so maintenance requires keeping diagnostics and metadata shape stable.

## Test/Build Signals
Primary pass signal: the scripted `build, get` invocations exit with the expected success or failure status. Observable checks come from stderr, cmp assertions emitted by the harness. Fixture-backed comparisons matter as well, because 4 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
