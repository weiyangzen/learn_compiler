# Research: sources/gcc/libgo/go/cmd/go/testdata/script/gopath_vendor_dup_err.txt

## Purpose
The file is a `cmd/go` script test rather than production Go code. It exercises GOPATH-mode package resolution and filesystem layout for vendor dup err. It runs under GOPATH mode. Embedded fixtures (4) define the minimal file tree that the script loads, builds, edits, or compares. The inline comments show the author intent: Issue 17119: Test more duplicate load errors..

## Important APIs/Data Structures
Primary `go` entrypoints: build. Important environment switches: GO111MODULE. Harness directives and platform gates: !net. Observed assertion primitives: stderr. Embedded data structures are the inline fixtures such as dupload/dupload.go, dupload/p/p.go, dupload/p2/p2.go, dupload/vendor/p/p.go.

## Control Flow
The script starts by pinning the execution environment through GO111MODULE. It then runs 1 `go` invocations centered on build, including 1 expected failures. Each stage is validated with harness checks such as stderr. The script also includes 1 non-`go` negative checks to confirm failure paths outside the command runner. The tail of the file embeds 4 fixtures that materialize the packages, modules, overlays, or golden outputs consumed by the earlier commands.

## Dependencies
The script depends on the `cmd/go` script-test harness, which interprets command lines, environment mutations, and inline file fixtures. Behavior is parameterized by environment variables including GO111MODULE. Directive tags such as !net add platform, network, or short-test constraints. Inline dependencies include fixture files like dupload/dupload.go, dupload/p/p.go, dupload/p2/p2.go, dupload/vendor/p/p.go.

## Integration Points
The test integrates with GOPATH package discovery, import resolution, and load error reporting. It also crosses into the temporary workspace builder that expands inline fixtures like  (dupload/dupload.go; package main),  (dupload/p/p.go; package p),  (dupload/p2/p2.go; package p2),  (dupload/vendor/p/p.go; package p). Mode-selection variables tie the scenario directly to package root discovery, import resolution, and install/cache layout decisions.

## Risks
This test is sensitive to user-facing wording because many checks match exact `stdout` or `stderr` fragments.

## Test/Build Signals
Primary pass signal: the scripted `build` invocations exit with the expected success or failure status. Observable checks come from stderr assertions emitted by the harness. Fixture-backed comparisons matter as well, because 4 inline files provide packages, `go.mod` state, overlays, or golden text used by the assertions. A report is trustworthy when those signals collectively demonstrate that `cmd/go` chose the intended code path, emitted the expected diagnostics, and left the filesystem or cache in the asserted state.
