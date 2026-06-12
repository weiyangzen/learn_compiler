# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_test.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_test`. It uses the script test harness to validate `go list` package and module reporting, missing-import resolution and package-to-module selection, module-aware test loading and caching, and 1 more; the lead scenario is: TODO(bcmills): Convert the 'go test' calls below to 'go list -test' once 'go list' is more sensitive to package loading errors.

## Important APIs/data structures
The primary script-test API surface is `go list -test`, `go list -deps`, `go list all`, `go list -deps -test`, `go list -test all`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `a/go.mod.empty` carries supporting fixture text beginning with `module example.com/user/a`, `a/a.go` defines package `a`, `a/a_test.go` defines package `a` and imports `testing`, `rsc.io/quote`, `b/go.mod` declares module `example.com/user/b`, and 11 more. Named entities under test include module `example.com/user/a`, module `example.com/user/b`, module `example.com/c_test`, module `example.com/d`, module `example.com/e_test`, import `testing`, import `rsc.io/quote`, package `a`, and 8 more.

## Control flow
The script drives the scenario in command order: `go list -test`, `go list -deps`, `go list all`, `go list -deps -test`, `go list -test all`, `go list -test`, `go list -test`, `go list -test`, and 2 more. Between and after those commands it validates state with `env GO111MODULE=on`, `env GOFLAGS=-mod=mod`, `[short] skip`, `cd a/`, `cp go.mod.empty go.mod`, `! stderr error`, `cp go.mod.empty go.mod`, `! stdout ^testing$`, `cp go.mod.empty go.mod`, `stdout ^testing$`, and 17 more, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `a/go.mod.empty`, `a/a.go`, `a/a_test.go`, `b/go.mod`, `b/b.go`, `b/b_test.go`, and 9 more, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`, `GOFLAGS=-mod=mod`. The scenario depends on inline fixture files `a/go.mod.empty`, `a/a.go`, `a/a_test.go`, `b/go.mod`, `b/b.go`, `b/b_test.go`, `c_test/go.mod`, `c_test/umm.go`, and 7 more. Harness-side dependencies include `stdout` assertions, `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, missing-import resolution and package-to-module selection, module-aware test loading and caching, and 1 more path rather than with a standalone library API. Inline modules `example.com/user/a`, `example.com/user/b`, `example.com/c_test`, `example.com/d`, `example.com/e_test` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `testing`, `rsc.io/quote`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go list -test`, `go list -deps`, `go list all`, `go list -deps -test`, `go list -test all`, `go list -test`, `go list -test`, `go list -test`, and 2 more. Pass/fail is refined by `env GO111MODULE=on`, `env GOFLAGS=-mod=mod`, `cd a/`, `cp go.mod.empty go.mod`, `! stderr error`, `cp go.mod.empty go.mod`, `! stdout ^testing$`, `cp go.mod.empty go.mod`, `stdout ^testing$`, `stdout ^rsc.io/quote$`, and 16 more, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
