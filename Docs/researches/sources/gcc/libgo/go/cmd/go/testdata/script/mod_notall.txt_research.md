# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_notall.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_notall`. It uses the script test harness to validate `go list` package and module reporting, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 2 more; the lead scenario is: This test demonstrates go commands that combine the 'all' pattern with packages outside of 'all'.

## Important APIs/data structures
The primary script-test API surface is `go list -deps all x/otherroot`, `go list -deps -test all x/otherroot`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require`, `replace` directives. Key inline data structures and fixtures are `m.go` defines package `m` and imports `x/inall`, `m_test.go` defines package `m_test` and imports `x/inall/fromtest`, `go.mod` declares module `m` with `go`, `require`, `replace` directives, `x/go.mod` declares module `x` with `go` directives, and 12 more. Named entities under test include module `m`, module `x`, module `y`, import `x/inall`, import `x/inall/fromtest`, import `x/inall/fromtestinall`, import `x/otherdep`, import `x/fromotherroottest`, and 14 more.

## Control flow
The script drives the scenario in command order: `go list -deps all x/otherroot`, `go list -deps -test all x/otherroot`. Between and after those commands it validates state with `env GOFLAGS=-mod=mod`, `cp go.mod go.mod.orig`, `stdout '^x/inall$'`, `stdout '^x/inall/fromtest$'`, `stdout '^x/inall/fromtestinall$'`, `stdout '^x/otherroot$'`, `stdout '^x/otherdep$'`, `! stdout '^x/fromotherroottest$'`, `! stdout '^y/fromotherdeptest$'`, `cmp go.mod go.mod.orig`, and 8 more, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `m.go`, `m_test.go`, `go.mod`, `x/go.mod`, `x/inall/inall.go`, `x/inall/inall_test.go`, and 10 more, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GOFLAGS=-mod=mod`. The scenario depends on inline fixture files `m.go`, `m_test.go`, `go.mod`, `x/go.mod`, `x/inall/inall.go`, `x/inall/inall_test.go`, `x/inall/fromtest/fromtest.go`, `x/inall/fromtestinall/fromtestinall.go`, and 8 more. Harness-side dependencies include `stdout` assertions, `cmp` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 2 more path rather than with a standalone library API. Inline modules `m`, `x`, `y` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `x/inall`, `x/inall/fromtest`, `x/inall/fromtestinall`, `x/otherdep`, `x/fromotherroottest`, `y/fromotherdeptest`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go list -deps all x/otherroot`, `go list -deps -test all x/otherroot`. Pass/fail is refined by `env GOFLAGS=-mod=mod`, `cp go.mod go.mod.orig`, `stdout '^x/inall$'`, `stdout '^x/inall/fromtest$'`, `stdout '^x/inall/fromtestinall$'`, `stdout '^x/otherroot$'`, `stdout '^x/otherdep$'`, `! stdout '^x/fromotherroottest$'`, `! stdout '^y/fromotherdeptest$'`, `cmp go.mod go.mod.orig`, and 8 more, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
