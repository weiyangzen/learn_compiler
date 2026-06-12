# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_tidy_quote.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_tidy_quote`. It uses the script test harness to validate module graph cleanup and requirement pruning, missing-import resolution and package-to-module selection, module-aware test loading and caching; the lead scenario is: Check that mod tidy does not introduce repeated require statements when input go.mod has quoted requirements.

## Important APIs/data structures
The primary script-test API surface is `go mod tidy`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `require` directives. Key inline data structures and fixtures are `go.mod` declares module `x`, `x.go` defines package `x` and imports `rsc.io/quote`, `go.mod2` carries supporting fixture text beginning with `module x`. Named entities under test include module `x`, import `rsc.io/quote`, package `x`.

## Control flow
The script drives the scenario in command order: `go mod tidy`, `go mod tidy`. Between and after those commands it validates state with `env GO111MODULE=on`, `grep -count=1 rsc.io/quote go.mod`, `cp go.mod2 go.mod`, `grep -count=1 rsc.io/quote go.mod`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `x.go`, `go.mod2`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod`, `x.go`, `go.mod2`. Harness-side dependencies include `grep` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, missing-import resolution and package-to-module selection, module-aware test loading and caching path rather than with a standalone library API. Inline modules `x` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `rsc.io/quote`, which force the loader to cross module boundaries or query versions. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result.

## Test/build signals
Primary build/test signals come from `go mod tidy`, `go mod tidy`. Pass/fail is refined by `env GO111MODULE=on`, `grep -count=1 rsc.io/quote go.mod`, `cp go.mod2 go.mod`, `grep -count=1 rsc.io/quote go.mod`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
