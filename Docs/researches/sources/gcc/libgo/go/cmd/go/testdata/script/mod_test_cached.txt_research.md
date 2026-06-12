# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_test_cached.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_test_cached`. It uses the script test harness to validate missing-import resolution and package-to-module selection, module-aware test loading and caching, module-aware `go run` package selection; the lead scenario is: The first run of a test should not be cached. The second run should be.

## Important APIs/data structures
The primary script-test API surface is `go test -run=WriteTmp .`, `go test -run=WriteTmp`, `go test -run=WriteTmp ./foo_test.go`, `go test -run=ReadTestdata .`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module` directives. Key inline data structures and fixtures are `go.mod` declares module `golang.org/issue/29111/foo`, `foo.go` defines package `foo`, `testdata/foo.txt` carries supporting fixture text beginning with `foo`, `testdata/bar.txt` carries supporting fixture text beginning with `bar`, and 1 more. Named entities under test include module `golang.org/issue/29111/foo`, package `foo`, package `foo_test`.

## Control flow
The script drives the scenario in command order: `go test -run=WriteTmp .`, `go test -run=WriteTmp .`, `go test -run=WriteTmp`, `go test -run=WriteTmp`, `go test -run=WriteTmp ./foo_test.go`, `go test -run=WriteTmp ./foo_test.go`, `go test -run=ReadTestdata .`, `go test -run=ReadTestdata .`, and 1 more. Between and after those commands it validates state with `[short] skip`, `env GO111MODULE=on`, `env GOCACHE=$WORK/gocache`, `env GODEBUG=gocachetest=1`, `! stdout '(cached)'`, `stdout '(cached)'`, `! stdout '(cached)'`, `! stdout '(cached)'`, `! stdout '(cached)'`, `! stdout '(cached)'`, and 6 more, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `foo.go`, `testdata/foo.txt`, `testdata/bar.txt`, `foo_test.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`, `GOCACHE=$WORK/gocache`, `GODEBUG=gocachetest=1`. The scenario depends on inline fixture files `go.mod`, `foo.go`, `testdata/foo.txt`, `testdata/bar.txt`, `foo_test.go`. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s missing-import resolution and package-to-module selection, module-aware test loading and caching, module-aware `go run` package selection path rather than with a standalone library API. Inline modules `golang.org/issue/29111/foo` act as the upstream and downstream graph nodes that `cmd/go` resolves.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go test -run=WriteTmp .`, `go test -run=WriteTmp .`, `go test -run=WriteTmp`, `go test -run=WriteTmp`, `go test -run=WriteTmp ./foo_test.go`, `go test -run=WriteTmp ./foo_test.go`, `go test -run=ReadTestdata .`, `go test -run=ReadTestdata .`, and 1 more. Pass/fail is refined by `env GO111MODULE=on`, `env GOCACHE=$WORK/gocache`, `env GODEBUG=gocachetest=1`, `! stdout '(cached)'`, `stdout '(cached)'`, `! stdout '(cached)'`, `! stdout '(cached)'`, `! stdout '(cached)'`, `! stdout '(cached)'`, `exec sleep 2`, and 4 more, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
