# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_tidy_oldgo.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_tidy_oldgo`. It uses the script test harness to validate module graph cleanup and requirement pruning, missing-import resolution and package-to-module selection, module-aware test loading and caching; the lead scenario is: Modules were introduced in Go 1.11, but for various reasons users may decide to declare a (much!) older go version in their go.mod file. Modules with very old versions should not be rejected, and should have the same module-graph semantics as in Go 1.11.

## Important APIs/data structures
The primary script-test API surface is `go mod tidy`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require` directives. Key inline data structures and fixtures are `go.mod` declares module `example.com/legacy/go1` with `go`, `require` directives, `main.go` defines package `main` and imports `golang.org/x/text/language`. Named entities under test include module `example.com/legacy/go1`, import `golang.org/x/text/language`, package `main`.

## Control flow
The script drives the scenario in command order: `go mod tidy`. Between and after those commands it validates state with `cp go.mod go.mod.orig`, `cmp go.mod go.mod.orig`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `main.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `main.go`. Harness-side dependencies include `cmp` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, missing-import resolution and package-to-module selection, module-aware test loading and caching path rather than with a standalone library API. Inline modules `example.com/legacy/go1` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `golang.org/x/text/language`, which force the loader to cross module boundaries or query versions. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result.

## Test/build signals
Primary build/test signals come from `go mod tidy`. Pass/fail is refined by `cp go.mod go.mod.orig`, `cmp go.mod go.mod.orig`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
