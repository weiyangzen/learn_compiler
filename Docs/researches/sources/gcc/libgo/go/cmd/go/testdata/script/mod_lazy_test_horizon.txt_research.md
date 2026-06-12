# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_lazy_test_horizon.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_lazy_test_horizon`. It uses the script test harness to validate lazy module loading and graph horizon selection, `go list` package and module reporting, `replace` directive rewriting and local module substitution, and 4 more; the lead scenario is: This file demonstrates the effect of lazy loading on the selected versions of test dependencies.

## Important APIs/data structures
The primary script-test API surface is `go list -m c`, `go mod edit -go=1.17`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require`, `replace` directives. Key inline data structures and fixtures are `m.go` defines package `m` and imports `a`, `x`, `go.mod` declares module `m` with `go`, `require`, `replace` directives, `a1/go.mod` declares module `a` with `go`, `require` directives, `a1/a.go` defines package `a`, and 11 more. Named entities under test include module `m`, module `a`, module `b`, module `c`, module `x`, import `b`, package `m`, package `a`, and 6 more.

## Control flow
The script drives the scenario in command order: `go list -m c`, `go mod edit -go=1.17`, `go list -m c`. Between and after those commands it validates state with `stdout '^c v0.2.0 '`, `[!short] go test -v x`, `[!short] stdout ' c v0.2.0$'`, `stdout '^c v0.1.0'`, `[!short] go test -v x`, `[!short] stdout ' c v0.1.0$'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `m.go`, `go.mod`, `a1/go.mod`, `a1/a.go`, `a1/a_test.go`, `b1/go.mod`, and 9 more, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `m.go`, `go.mod`, `a1/go.mod`, `a1/a.go`, `a1/a_test.go`, `b1/go.mod`, `b1/b.go`, `b1/b_test.go`, and 7 more. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s lazy module loading and graph horizon selection, `go list` package and module reporting, `replace` directive rewriting and local module substitution, and 4 more path rather than with a standalone library API. Inline modules `m`, `a`, `b`, `c`, `x` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `b`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Lazy-loading fixtures are exposed to regressions in horizon computation: adding or removing one test import can unexpectedly reshape the retained graph.

## Test/build signals
Primary build/test signals come from `go list -m c`, `go mod edit -go=1.17`, `go list -m c`. Pass/fail is refined by `stdout '^c v0.2.0 '`, `stdout '^c v0.1.0'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
