# Research: sources/gcc/libgo/go/cmd/go/testdata/script/gopath_std_vendor.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises GOPATH-mode package resolution and filesystem layout for std vendor. It runs under GOPATH mode. Embedded fixtures (4) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: A package importing 'net/http' should resolve its dependencies, to the package 'vendor/golang.org/x/net/http2/hpack' within GOROOT., In the presence of $GOPATH/src/vendor/golang.org/x/net/http2/hpack,.

## Important APIs/Data Structures
Primary `go` entrypoints: list, build. Important environment switches: GO111MODULE. Harness directives and platform gates: !gc. Observed assertion primitives: stdout. Embedded data structures are the inline fixtures such as issue16333/issue16333.go, issue16333/issue16333_test.go, importnethttp/http.go, $GOPATH/src/vendor/golang.org/x/net/http2/hpack/hpack.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. Setup and mutation are driven by 2 directory changes. It then runs 5 `go` invocations centered on list, build. Each stage is validated with harness checks such as stdout. The script also includes 3 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 4 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Directive tags such as !gc add platform, network, or short-test constraints. Inline dependencies include fixture files like issue16333/issue16333.go, issue16333/issue16333_test.go, importnethttp/http.go, $GOPATH/src/vendor/golang.org/x/net/http2/hpack/hpack.go.

## Integration Points
The test integrates with GOPATH package discovery, import resolution, and load error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (issue16333/issue16333.go; package vendoring17),  (issue16333/issue16333_test.go; package vendoring17),  (importnethttp/http.go; package importnethttp),  ($GOPATH/src/vendor/golang.org/x/net/http2/hpack/hpack.go; package hpack). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `list, build` invocations exit with the expected success or failure status. Observable checks come from stdout assertions emitted by the harness. Fixture-backed comparisons matter as well, because 4 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
