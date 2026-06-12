# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_multirepo.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_multirepo`. It uses the script test harness to validate `go list` package and module reporting, `go mod init` path inference and bootstrap behavior, missing-import resolution and package-to-module selection, and 2 more; the lead scenario is: initial standalone module should use no downloaded modules

## Important APIs/data structures
The primary script-test API surface is `go list -deps -f {{.Dir}}`, `go get .`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `require` directives. Key inline data structures and fixtures are `go.mod` declares module `rsc.io/quote`, `x.go` defines package `quote`, `tmp/use_v2.go` defines package `quote` and imports `rsc.io/quote/v2`, `tmp/use_v2.mod` carries supporting fixture text beginning with `module rsc.io/quote`, and 1 more. Named entities under test include module `rsc.io/quote`, import `rsc.io/quote/v2`, package `quote`, package `rsc.io/quote/v2`.

## Control flow
The script drives the scenario in command order: `go list -deps -f {{.Dir}}`, `go get .`, `go list -deps -f {{.Dir}}`, `go list -deps -f {{.Dir}}`, `go list -deps -f {{.Dir}}`. Between and after those commands it validates state with `env GO111MODULE=on`, `! stdout 'pkg[\\/]mod'`, `cp tmp/use_v2.go x.go`, `stdout 'pkg[\\/]mod[\\/]rsc.io[\\/]quote[\\/]v2@v2.0.1$'`, `cp tmp/use_v2.mod go.mod`, `stdout 'pkg[\\/]mod[\\/]rsc.io[\\/]quote[\\/]v2@v2.0.1$'`, `mkdir v2`, `cp x.go v2/x.go`, `cp tmp/v2.mod v2/go.mod`, `stdout 'pkg[\\/]mod[\\/]rsc.io[\\/]quote[\\/]v2@v2.0.1$'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `x.go`, `tmp/use_v2.go`, `tmp/use_v2.mod`, `tmp/v2.mod`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod`, `x.go`, `tmp/use_v2.go`, `tmp/use_v2.mod`, `tmp/v2.mod`. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, `go mod init` path inference and bootstrap behavior, missing-import resolution and package-to-module selection, and 2 more path rather than with a standalone library API. Inline modules `rsc.io/quote` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `rsc.io/quote/v2`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go list -deps -f {{.Dir}}`, `go get .`, `go list -deps -f {{.Dir}}`, `go list -deps -f {{.Dir}}`, `go list -deps -f {{.Dir}}`. Pass/fail is refined by `env GO111MODULE=on`, `! stdout 'pkg[\\/]mod'`, `cp tmp/use_v2.go x.go`, `stdout 'pkg[\\/]mod[\\/]rsc.io[\\/]quote[\\/]v2@v2.0.1$'`, `cp tmp/use_v2.mod go.mod`, `stdout 'pkg[\\/]mod[\\/]rsc.io[\\/]quote[\\/]v2@v2.0.1$'`, `mkdir v2`, `cp x.go v2/x.go`, `cp tmp/v2.mod v2/go.mod`, `stdout 'pkg[\\/]mod[\\/]rsc.io[\\/]quote[\\/]v2@v2.0.1$'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
