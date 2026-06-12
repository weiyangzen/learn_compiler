# Research: sources/gcc/libgo/go/cmd/go/testdata/script/build_overlay.txt

## Purpose
This file is a `cmd/go` script-test case for the `build overlay` scenario. It encodes a reproducible command transcript that the script harness executes to verify tool behavior, error messages, filesystem side effects, and environment-sensitive branches.

## Important APIs/Data Structures
The core data structure is the line-oriented script DSL used by Go's test harness. This instance contains 63 executable directive line(s) using verbs such as `go`, `stdout`, `exec`, `cp`, `cd`, `env`, `skip`, `stop`. It also embeds 25 fixture file(s) via `-- name --` sections, including `m/go.mod`, `m/dir2/h.go`, `m/dir/foo.txt`, `m/printpath/about.txt`, `m/overlay.json`, `m/cgo_hello_replace/cgo_hello_replace.go`, `m/cgo_hello_replace/cgo_header.h`, `m/cgo_hello_replace/hello.c`, and 17 more. Environment variables touched explicitly in the script are `GO111MODULE`.

## Control Flow
Execution is top-to-bottom, but the harness applies guard prefixes like `[short]`, `[cgo]`, `[!exec:gccgo]` before running each command. `!`-prefixed commands assert failure paths, and follow-up directives like `stderr`, `stdout`, `exists`, or `grep` validate observable behavior. Embedded file sections are materialized into the temporary test workspace before or during execution as needed.

## Dependencies
The script depends on the `cmd/go` test-script runner, the `go` command itself, and any helper commands invoked through the DSL. Visible external invocations include `./main$goexe`, `./print_abspath$GOEXE`, `./print_trimpath$GOEXE`, `./print_trimpath_two_files$GOEXE`, `./main_cgo_replace$GOEXE`, `./main_cgo_quote$GOEXE`, and 9 more. The embedded workspace content also ties the test to Go source parsing, module/GOPATH mode selection, and OS or architecture conditions expressed by the guards.

## Integration Points
Its integration point is the `go/cmd/go/testdata/script` directory, where the filename becomes the test scenario identifier. The harness reads the script text, provisions embedded files into a sandbox, executes the directives, and compares the resulting output or filesystem state against the expectations encoded in the same file.

## Risks
These tests are intentionally brittle in a useful way: changing command order, guard conditions, exact stderr regexes, or fixture contents can invalidate a regression scenario without changing any production code. This script is especially sensitive to platform branching, environment defaults, and exact wording of failure messages because it uses 5 failure assertion(s) and text-matching checks.

## Test/Build Signals
The main signals are structural: 63 directive line(s), 25 embedded file(s), guard prefixes `[short]`, `[cgo]`, `[!exec:gccgo]`, and verb frequency led by `go`, `stdout`, `exec`, `cp`, `cd`, `env`, and 2 more. When this script passes, it confirms both the direct `go` behavior under test and the surrounding harness assumptions about environment setup, temp-file layout, and expected diagnostics.
