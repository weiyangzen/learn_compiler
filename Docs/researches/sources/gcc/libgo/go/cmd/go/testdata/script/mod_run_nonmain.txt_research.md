# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_run_nonmain.txt

## Purpose
This script is a `cmd/go` behavior fixture for `mod_run_nonmain`. It exercises module-aware test loading and caching, module-aware `go run` package selection, module zip and metadata loading failure paths through `! go run $PWD`, `! go run .`, `! go run ./...`, using inline fixtures to pin the expected module-graph or package-loading outcome.

## Important APIs/data structures
The primary script-test API surface is `! go run $PWD`, `! go run .`, `! go run ./...`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `go.mod` declares module `example.net/nonmain` with `go` directives, `nonmain.go` defines package `nonmain`. Named entities under test include module `example.net/nonmain`, package `nonmain`.

## Control flow
The script drives the scenario in command order: `! go run $PWD`, `! go run .`, `! go run ./...`. Between and after those commands it validates state with `! stderr 'no packages loaded'`, `stderr '^package example.net/nonmain is not a main package$'`, `stderr '^package example.net/nonmain is not a main package$'`, `stderr '^go: warning: "\./\.\.\." matched only non-main packages$'`, `stderr '^go: no packages loaded from \./\.\.\.$'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `nonmain.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `nonmain.go`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s module-aware test loading and caching, module-aware `go run` package selection, module zip and metadata loading failure paths path rather than with a standalone library API. Inline modules `example.net/nonmain` act as the upstream and downstream graph nodes that `cmd/go` resolves. Executable package selection is part of the integration surface because the script asks `cmd/go` to resolve runnable packages by path and version.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `! go run $PWD`, `! go run .`, `! go run ./...`. Pass/fail is refined by `! stderr 'no packages loaded'`, `stderr '^package example.net/nonmain is not a main package$'`, `stderr '^package example.net/nonmain is not a main package$'`, `stderr '^go: warning: "\./\.\.\." matched only non-main packages$'`, `stderr '^go: no packages loaded from \./\.\.\.$'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
