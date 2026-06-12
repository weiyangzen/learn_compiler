# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_issue35317.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_issue35317`. It uses the script test harness to validate `go mod init` path inference and bootstrap behavior, module-aware test loading and caching; the lead scenario is: Regression test for golang.org/issue/35317: 'go get' with multiple module-only arguments was racy.

## Important APIs/data structures
The primary script-test API surface is `go mod init example.com`, `go get golang.org/x/text@v0.3.0 golang.org/x/internal@v0.1.0 golang.org/x/exp@none`, which drives the `go` command under the txtar-style harness.

## Control flow
The script drives the scenario in command order: `go mod init example.com`, `go get golang.org/x/text@v0.3.0 golang.org/x/internal@v0.1.0 golang.org/x/exp@none`. Between and after those commands it validates state with `env GO111MODULE=on`, `[short] skip`, so success depends on exact output text, selected modules, or generated file contents.

## Dependencies
Environment preconditions include `GO111MODULE=on`.

## Integration points
The script integrates with `cmd/go`'s `go mod init` path inference and bootstrap behavior, module-aware test loading and caching path rather than with a standalone library API.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct.

## Test/build signals
Primary build/test signals come from `go mod init example.com`, `go get golang.org/x/text@v0.3.0 golang.org/x/internal@v0.1.0 golang.org/x/exp@none`. Pass/fail is refined by `env GO111MODULE=on`, which verify module listings, diagnostics, rewritten files, or existence checks.
