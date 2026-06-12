# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_run_path.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_run_path`. It uses the script test harness to validate module-aware test loading and caching, module-aware `go run` package selection; the lead scenario is: Test that go run does not get confused by conflict between go.mod's module path and what you'd expect from GOPATH. golang.org/issue/26046.

## Important APIs/data structures
The primary script-test API surface is `go run main.go`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module` directives. Key inline data structures and fixtures are `$GOPATH/src/example.com/hello/go.mod` declares module `example.com/hello/v2`, `$GOPATH/src/example.com/hello/main.go` defines package `main`. Named entities under test include module `example.com/hello/v2`, package `main`.

## Control flow
The script drives the scenario in command order: `go run main.go`. Between and after those commands it validates state with `env GO111MODULE=on`, `cd $GOPATH/src/example.com/hello`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `$GOPATH/src/example.com/hello/go.mod`, `$GOPATH/src/example.com/hello/main.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `$GOPATH/src/example.com/hello/go.mod`, `$GOPATH/src/example.com/hello/main.go`.

## Integration points
The script integrates with `cmd/go`'s module-aware test loading and caching, module-aware `go run` package selection path rather than with a standalone library API. Inline modules `example.com/hello/v2` act as the upstream and downstream graph nodes that `cmd/go` resolves. Executable package selection is part of the integration surface because the script asks `cmd/go` to resolve runnable packages by path and version.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result.

## Test/build signals
Primary build/test signals come from `go run main.go`. Pass/fail is refined by `env GO111MODULE=on`, `cd $GOPATH/src/example.com/hello`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
