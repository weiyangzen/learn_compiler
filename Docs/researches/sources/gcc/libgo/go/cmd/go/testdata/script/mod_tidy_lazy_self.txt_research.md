# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_tidy_lazy_self.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_tidy_lazy_self`. It uses the script test harness to validate module graph cleanup and requirement pruning, lazy module loading and graph horizon selection, `go list` package and module reporting, and 7 more; the lead scenario is: Regression test for https://golang.org/issue/46078: 'go mod tidy' should not panic if the main module initially requires an older version of itself.

## Important APIs/data structures
The primary script-test API surface is `go list -m all`, `go mod tidy`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `replace`, `require` directives. Key inline data structures and fixtures are `go.mod` declares module `golang.org/issue/46078` with `go`, `replace`, `require` directives, `go.mod.tidy` carries supporting fixture text beginning with `module golang.org/issue/46078`, `issue46078/issue.go` defines package `issue46078` and imports `example.net/x`, `old/go.mod` declares module `golang.org/issue/46078` with `go`, `require` directives, and 2 more. Named entities under test include module `golang.org/issue/46078`, module `example.net/x`, import `example.net/x`, package `issue46078`, package `x`.

## Control flow
The script drives the scenario in command order: `go list -m all`, `go mod tidy`. Between and after those commands it validates state with `stdout '^golang.org/issue/46078$'`, `cmp go.mod go.mod.tidy`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `go.mod.tidy`, `issue46078/issue.go`, `old/go.mod`, `x/go.mod`, `x/x.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `go.mod.tidy`, `issue46078/issue.go`, `old/go.mod`, `x/go.mod`, `x/x.go`. Harness-side dependencies include `stdout` assertions, `cmp` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, lazy module loading and graph horizon selection, `go list` package and module reporting, and 7 more path rather than with a standalone library API. Inline modules `golang.org/issue/46078`, `example.net/x` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `example.net/x`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior. Lazy-loading fixtures are exposed to regressions in horizon computation: adding or removing one test import can unexpectedly reshape the retained graph.

## Test/build signals
Primary build/test signals come from `go list -m all`, `go mod tidy`. Pass/fail is refined by `stdout '^golang.org/issue/46078$'`, `cmp go.mod go.mod.tidy`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
