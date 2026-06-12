# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_patterns_vendor.txt

## Purpose
This script is a `cmd/go` behavior fixture for `mod_patterns_vendor`. It exercises `go list` package and module reporting, vendor-mode package pattern resolution, module-aware test loading and caching through `go list -mod=vendor example.com/...`, using inline fixtures to pin the expected module-graph or package-loading outcome.

## Important APIs/data structures
The primary script-test API surface is `go list -mod=vendor example.com/...`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module` directives. Key inline data structures and fixtures are `go.mod` declares module `example.com/m`, `vendor/modules.txt` carries supporting fixture text beginning with `# example.com/x v0.0.0`, `vendor/example.com/x/go.mod` declares module `example.com/x`, `vendor/example.com/x/x.go` defines package `x`, and 3 more. Named entities under test include module `example.com/m`, module `example.com/x`, module `example.com/x/y`, package `x`, package `y`, package `z`.

## Control flow
The script drives the scenario in command order: `go list -mod=vendor example.com/...`. Between and after those commands it validates state with `env GO111MODULE=on`, `stdout ^example.com/x$`, `stdout ^example.com/x/y$`, `! stdout ^example.com/x/vendor`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `vendor/modules.txt`, `vendor/example.com/x/go.mod`, `vendor/example.com/x/x.go`, `vendor/example.com/x/y/go.mod`, `vendor/example.com/x/y/y.go`, and 1 more, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod`, `vendor/modules.txt`, `vendor/example.com/x/go.mod`, `vendor/example.com/x/x.go`, `vendor/example.com/x/y/go.mod`, `vendor/example.com/x/y/y.go`, `vendor/example.com/x/vendor/z/z.go`. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, vendor-mode package pattern resolution, module-aware test loading and caching path rather than with a standalone library API. Inline modules `example.com/m`, `example.com/x`, `example.com/x/y` act as the upstream and downstream graph nodes that `cmd/go` resolves. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go list -mod=vendor example.com/...`. Pass/fail is refined by `env GO111MODULE=on`, `stdout ^example.com/x$`, `stdout ^example.com/x/y$`, `! stdout ^example.com/x/vendor`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
