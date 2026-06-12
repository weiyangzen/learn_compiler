# Research: sources/gcc/libgo/go/cmd/go/testdata/script/build_GOTMPDIR.txt

## Purpose
This file is a `cmd/go` script-test case for the `build GOTMPDIR` scenario. It encodes a reproducible command transcript that the script harness executes to verify tool behavior, error messages, filesystem side effects, and environment-sensitive branches. The leading comments describe it as: "Set GOCACHE to a clean directory to ensure that 'go build' has work to report.."

## Important APIs/Data Structures
The core data structure is the line-oriented script DSL used by Go's test harness. This instance contains 25 executable directive line(s) using verbs such as `go`, `stderr`, `env`, `stdout`, `cp`, `mkdir`, `rm`. It also embeds 2 fixture file(s) via `-- name --` sections, including `go.mod`, `hello.go`. Environment variables touched explicitly in the script are `GOCACHE`, `GOTMPDIR`.

## Control Flow
Execution is top-to-bottom, but the harness applies guard prefixes like `[!windows]`, `[windows]` before running each command. `!`-prefixed commands assert failure paths, and follow-up directives like `stderr`, `stdout`, `exists`, or `grep` validate observable behavior. Embedded file sections are materialized into the temporary test workspace before or during execution as needed.

## Dependencies
The script depends on the `cmd/go` test-script runner, the `go` command itself, and any helper commands invoked through the DSL. Visible external invocations include none. The embedded workspace content also ties the test to Go source parsing, module/GOPATH mode selection, and OS or architecture conditions expressed by the guards.

## Integration Points
Its integration point is the `go/cmd/go/testdata/script` directory, where the filename becomes the test scenario identifier. The harness reads the script text, provisions embedded files into a sandbox, executes the directives, and compares the resulting output or filesystem state against the expectations encoded in the same file.

## Risks
These tests are intentionally brittle in a useful way: changing command order, guard conditions, exact stderr regexes, or fixture contents can invalidate a regression scenario without changing any production code. This script is especially sensitive to platform branching, environment defaults, and exact wording of failure messages because it uses 6 failure assertion(s) and text-matching checks.

## Test/Build Signals
The main signals are structural: 25 directive line(s), 2 embedded file(s), guard prefixes `[!windows]`, `[windows]`, and verb frequency led by `go`, `stderr`, `env`, `stdout`, `cp`, `mkdir`, and 1 more. When this script passes, it confirms both the direct `go` behavior under test and the surrounding harness assumptions about environment setup, temp-file layout, and expected diagnostics.
