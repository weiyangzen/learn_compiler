# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_off_init.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_off_init`. It uses the script test harness to validate `go mod init` path inference and bootstrap behavior, module-aware test loading and caching; the lead scenario is: 'go mod init' should refuse to initialize a module if it will be ignored anyway due to GO111MODULE=off.

## Important APIs/data structures
The primary script-test API surface is `! go mod init`, which drives the `go` command under the txtar-style harness.

## Control flow
The script drives the scenario in command order: `! go mod init`. Between and after those commands it validates state with `env GO111MODULE=off`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, so success depends on exact output text, selected modules, or generated file contents.

## Dependencies
Environment preconditions include `GO111MODULE=off`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go mod init` path inference and bootstrap behavior, module-aware test loading and caching path rather than with a standalone library API.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `! go mod init`. Pass/fail is refined by `env GO111MODULE=off`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, which verify module listings, diagnostics, rewritten files, or existence checks.
