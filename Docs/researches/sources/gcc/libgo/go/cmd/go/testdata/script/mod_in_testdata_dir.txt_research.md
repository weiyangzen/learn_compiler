# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_in_testdata_dir.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_in_testdata_dir`. It uses the script test harness to validate module graph cleanup and requirement pruning, vendor-mode package pattern resolution, `go mod init` path inference and bootstrap behavior, and 2 more; the lead scenario is: Regression test for golang.org/issue/28481: 'mod tidy' removed dependencies if the module root was within a directory named 'testdata' or '_foo'.

## Important APIs/data structures
The primary script-test API surface is `go mod init testdata.tld/foo`, `go get`, `go mod tidy`, `go mod vendor`, which drives the `go` command under the txtar-style harness. Key inline data structures and fixtures are `$WORK/testdata/main.go` defines package `foo` and imports `rsc.io/quote`, `$WORK/_ignored/main.go` defines package `foo` and imports `rsc.io/quote`. Named entities under test include import `rsc.io/quote`, package `foo`.

## Control flow
The script drives the scenario in command order: `go mod init testdata.tld/foo`, `go get`, `go mod tidy`, `go mod vendor`, `go mod init testdata.tld/foo`, `go get`, `go mod tidy`, `go mod vendor`. Between and after those commands it validates state with `env GO111MODULE=on`, `cd $WORK/testdata`, `grep 'rsc.io/quote' go.mod`, `grep 'rsc.io/quote' go.mod`, `[short] stop`, `exists vendor/rsc.io/quote`, `cd $WORK/_ignored`, `grep 'rsc.io/quote' go.mod`, `grep 'rsc.io/quote' go.mod`, `exists vendor/rsc.io/quote`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `$WORK/testdata/main.go`, `$WORK/_ignored/main.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `$WORK/testdata/main.go`, `$WORK/_ignored/main.go`. Harness-side dependencies include `grep` assertions, `exists` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, vendor-mode package pattern resolution, `go mod init` path inference and bootstrap behavior, and 2 more path rather than with a standalone library API. Package-level integration is driven by imports such as `rsc.io/quote`, which force the loader to cross module boundaries or query versions. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct.

## Test/build signals
Primary build/test signals come from `go mod init testdata.tld/foo`, `go get`, `go mod tidy`, `go mod vendor`, `go mod init testdata.tld/foo`, `go get`, `go mod tidy`, `go mod vendor`. Pass/fail is refined by `env GO111MODULE=on`, `cd $WORK/testdata`, `grep 'rsc.io/quote' go.mod`, `grep 'rsc.io/quote' go.mod`, `exists vendor/rsc.io/quote`, `cd $WORK/_ignored`, `grep 'rsc.io/quote' go.mod`, `grep 'rsc.io/quote' go.mod`, `exists vendor/rsc.io/quote`, which verify module listings, diagnostics, rewritten files, or existence checks.
