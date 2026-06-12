# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_off.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_off`. It uses the script test harness to validate `go mod init` path inference and bootstrap behavior, module-aware test loading and caching, module-aware `go run` package selection, and 1 more; the lead scenario is: This script tests that running go mod with GO111MODULE=off when outside of GOPATH will fatal with an error message, even with some source code in the directory and a go.mod.

## Important APIs/data structures
The primary script-test API surface is `! go mod init`, `! go mod graph`, `! go mod verify`, `! go mod download`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `sample.go` defines package `sample`, `go.mod` declares module `sample` with `go` directives. Named entities under test include module `sample`, package `sample`.

## Control flow
The script drives the scenario in command order: `! go mod init`, `! go mod graph`, `! go mod verify`, `! go mod download`, `! go mod init`, `! go mod graph`, `! go mod verify`, `! go mod download`. Between and after those commands it validates state with `env GO111MODULE=off`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, `mkdir z`, `cd z`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, and 1 more, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `sample.go`, `go.mod`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=off`. The scenario depends on inline fixture files `sample.go`, `go.mod`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go mod init` path inference and bootstrap behavior, module-aware test loading and caching, module-aware `go run` package selection, and 1 more path rather than with a standalone library API. Inline modules `sample` act as the upstream and downstream graph nodes that `cmd/go` resolves.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `! go mod init`, `! go mod graph`, `! go mod verify`, `! go mod download`, `! go mod init`, `! go mod graph`, `! go mod verify`, `! go mod download`. Pass/fail is refined by `env GO111MODULE=off`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, `mkdir z`, `cd z`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, `stderr 'go: modules disabled by GO111MODULE=off; see ''go help modules'''`, and 1 more, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
