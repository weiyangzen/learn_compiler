# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_missingpkg_prerelease.txt

## Purpose
This script is a `cmd/go` behavior fixture for `mod_missingpkg_prerelease`. It exercises `go list` package and module reporting, missing-import resolution and package-to-module selection, module-aware test loading and caching through `! go list -mod=mod -deps use.go`, using inline fixtures to pin the expected module-graph or package-loading outcome.

## Important APIs/data structures
The primary script-test API surface is `! go list -mod=mod -deps use.go`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `go.mod` declares module `m` with `go` directives, `use.go` defines package `use` and imports `example.com/missingpkg/deprecated`, `example.com/usemissingpre`. Named entities under test include module `m`, package `use`.

## Control flow
The script drives the scenario in command order: `! go list -mod=mod -deps use.go`. Between and after those commands it validates state with `env GO111MODULE=on`, `stderr '^use.go:4:2: package example.com/missingpkg/deprecated provided by example.com/missingpkg at latest version v1.0.0 but not at required version v1.0.1-beta$'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `use.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod`, `use.go`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, missing-import resolution and package-to-module selection, module-aware test loading and caching path rather than with a standalone library API. Inline modules `m` act as the upstream and downstream graph nodes that `cmd/go` resolves. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `! go list -mod=mod -deps use.go`. Pass/fail is refined by `env GO111MODULE=on`, `stderr '^use.go:4:2: package example.com/missingpkg/deprecated provided by example.com/missingpkg at latest version v1.0.0 but not at required version v1.0.1-beta$'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
