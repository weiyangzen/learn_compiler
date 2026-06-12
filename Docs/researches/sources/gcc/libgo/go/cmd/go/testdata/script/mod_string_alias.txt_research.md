# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_string_alias.txt

## Purpose
This script is a `cmd/go` behavior fixture for `mod_string_alias`. It exercises `go mod init` path inference and bootstrap behavior, module-aware test loading and caching through `go mod init golang.org/issue/27584`, `go build .`, using inline fixtures to pin the expected module-graph or package-loading outcome.

## Important APIs/data structures
The primary script-test API surface is `go mod init golang.org/issue/27584`, `go build .`, which drives the `go` command under the txtar-style harness. Key inline data structures and fixtures are `main.go` defines package `main`. Named entities under test include package `main`.

## Control flow
The script drives the scenario in command order: `go mod init golang.org/issue/27584`, `go build .`. Between and after those commands it validates state with `[short] skip`, `env GO111MODULE=on`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `main.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `main.go`.

## Integration points
The script integrates with `cmd/go`'s `go mod init` path inference and bootstrap behavior, module-aware test loading and caching path rather than with a standalone library API.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct.

## Test/build signals
Primary build/test signals come from `go mod init golang.org/issue/27584`, `go build .`. Pass/fail is refined by `env GO111MODULE=on`, which verify module listings, diagnostics, rewritten files, or existence checks.
