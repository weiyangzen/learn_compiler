# Research: sources/gcc/libgo/go/cmd/go/testdata/script/get_legacy.txt

## Purpose
This file is a `cmd/go` script-test case for the `get legacy` scenario. It encodes a reproducible command transcript that the script harness executes to verify tool behavior, error messages, filesystem side effects, and environment-sensitive branches. The leading comments describe it as: "This test was converted from a test in vendor_test.go (which no longer exists). That seems to imply that it's about vendoring semantics, but the test doesn't use 'go -mod=vendor' (and none of the fetched repos have ve...."

## Important APIs/Data Structures
The core data structure is the line-oriented script DSL used by Go's test harness. This instance contains 40 executable directive line(s) using verbs such as `go`, `rm`, `env`, `stdout`, `skip`. It also embeds 0 fixture file(s) via `-- name --` sections, including none. Environment variables touched explicitly in the script are `GO111MODULE`, `GOPATH`.

## Control Flow
Execution is top-to-bottom, but the harness applies guard prefixes like `[short]`, `[!exec:git]` before running each command. `!`-prefixed commands assert failure paths, and follow-up directives like `stderr`, `stdout`, `exists`, or `grep` validate observable behavior. Embedded file sections are materialized into the temporary test workspace before or during execution as needed.

## Dependencies
The script depends on the `cmd/go` test-script runner, the `go` command itself, and any helper commands invoked through the DSL. Visible external invocations include none. The embedded workspace content also ties the test to Go source parsing, module/GOPATH mode selection, and OS or architecture conditions expressed by the guards.

## Integration Points
Its integration point is the `go/cmd/go/testdata/script` directory, where the filename becomes the test scenario identifier. The harness reads the script text, provisions embedded files into a sandbox, executes the directives, and compares the resulting output or filesystem state against the expectations encoded in the same file.

## Risks
These tests are intentionally brittle in a useful way: changing command order, guard conditions, exact stderr regexes, or fixture contents can invalidate a regression scenario without changing any production code. This script is especially sensitive to platform branching, environment defaults, and exact wording of failure messages because it uses 2 failure assertion(s) and text-matching checks.

## Test/Build Signals
The main signals are structural: 40 directive line(s), 0 embedded file(s), guard prefixes `[short]`, `[!exec:git]`, and verb frequency led by `go`, `rm`, `env`, `stdout`, `skip`. When this script passes, it confirms both the direct `go` behavior under test and the surrounding harness assumptions about environment setup, temp-file layout, and expected diagnostics.
