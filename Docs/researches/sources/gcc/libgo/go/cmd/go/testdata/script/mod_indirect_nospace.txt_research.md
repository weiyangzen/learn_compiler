# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_indirect_nospace.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_indirect_nospace`. It uses the script test harness to validate module graph cleanup and requirement pruning, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 2 more; the lead scenario is: https://golang.org/issue/45932: "indirect" comments missing spaces should not be corrupted when the comment is removed.

## Important APIs/data structures
The primary script-test API surface is `go mod tidy`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require`, `replace` directives. Key inline data structures and fixtures are `go.mod` declares module `example.net/m` with `go`, `require`, `replace` directives, `go.mod.direct` carries supporting fixture text beginning with `module example.net/m`, `m.go` defines package `m` and imports `example.net/x`, `x/go.mod` declares module `example.net/x` with `go` directives, and 1 more. Named entities under test include module `example.net/m`, module `example.net/x`, import `example.net/x`, package `m`, package `x`.

## Control flow
The script drives the scenario in command order: `go mod tidy`. Between and after those commands it validates state with `cmp go.mod go.mod.direct`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `go.mod.direct`, `m.go`, `x/go.mod`, `x/x.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `go.mod.direct`, `m.go`, `x/go.mod`, `x/x.go`. Harness-side dependencies include `cmp` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 2 more path rather than with a standalone library API. Inline modules `example.net/m`, `example.net/x` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `example.net/x`, which force the loader to cross module boundaries or query versions. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior.

## Test/build signals
Primary build/test signals come from `go mod tidy`. Pass/fail is refined by `cmp go.mod go.mod.direct`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
