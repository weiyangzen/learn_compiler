# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_indirect.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_indirect`. It uses the script test harness to validate `go list` package and module reporting, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 3 more; the lead scenario is: golang.org/issue/31248: required modules imposed by dependency versions older than the selected version must still be taken into account.

## Important APIs/data structures
The primary script-test API surface is `go mod graph`, `go list -m all`, `go list all`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require`, `replace` directives. Key inline data structures and fixtures are `go.mod` declares module `main` with `go`, `require`, `replace` directives, `main.go` defines package `main` and imports `a`, `b`, `c`, `a/go.mod` declares module `a` with `go`, `require` directives, `a/a.go` defines package `a`, and 8 more. Named entities under test include module `main`, module `a`, module `b`, module `c`, module `x`, import `i`, package `main`, package `a`, and 3 more.

## Control flow
The script drives the scenario in command order: `go mod graph`, `go list -m all`, `go list all`. Between and after those commands it validates state with `env GO111MODULE=on`, `env GOFLAGS=-mod=readonly`, `stdout i@v0.1.0`, `stdout '^i v0.1.0'`, `stdout '^i$'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `main.go`, `a/go.mod`, `a/a.go`, `b/go.mod`, `b/b.go`, and 6 more, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`, `GOFLAGS=-mod=readonly`. The scenario depends on inline fixture files `go.mod`, `main.go`, `a/go.mod`, `a/a.go`, `b/go.mod`, `b/b.go`, `c/go.mod`, `c/c.go`, and 4 more. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 3 more path rather than with a standalone library API. Inline modules `main`, `a`, `b`, `c`, `x` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `i`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go mod graph`, `go list -m all`, `go list all`. Pass/fail is refined by `env GO111MODULE=on`, `env GOFLAGS=-mod=readonly`, `stdout i@v0.1.0`, `stdout '^i v0.1.0'`, `stdout '^i$'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
