# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_test_files.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_test_files`. It uses the script test harness to validate `go list` package and module reporting, `replace` directive rewriting and local module substitution, vendor-mode package pattern resolution, and 2 more; the lead scenario is: Testing an explicit source file should use the same import visibility as the package in the same directory.

## Important APIs/data structures
The primary script-test API surface is `go list -test -deps`, `go list -test -deps foo_test.go`, `go list -test -deps vendor/example.com/foo/foo_test.go`, `! go list -test -deps ../foo_test.go`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require`, `replace` directives. Key inline data structures and fixtures are `foo/go.mod` declares module `example.com/foo` with `go`, `require`, `replace` directives, `foo/internal.go` defines package `foo` and imports `example.com/internal`, `foo/foo_test.go` defines package `foo_test` and imports `testing`, `example.com/internal`, `hacks not enabled`, `internal/go.mod` declares module `example.com/internal`, and 1 more. Named entities under test include module `example.com/foo`, module `example.com/internal`, import `example.com/internal`, package `foo`, package `foo_test`, package `internal`.

## Control flow
The script drives the scenario in command order: `go list -test -deps`, `go list -test -deps foo_test.go`, `go list -test -deps vendor/example.com/foo/foo_test.go`, `! go list -test -deps ../foo_test.go`. Between and after those commands it validates state with `env GO111MODULE=on`, `cd foo`, `mkdir vendor/example.com/foo`, `cp foo_test.go vendor/example.com/foo`, `cp foo_test.go ../foo_test.go`, `stderr 'use of internal package'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `foo/go.mod`, `foo/internal.go`, `foo/foo_test.go`, `internal/go.mod`, `internal/internal.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `foo/go.mod`, `foo/internal.go`, `foo/foo_test.go`, `internal/go.mod`, `internal/internal.go`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, `replace` directive rewriting and local module substitution, vendor-mode package pattern resolution, and 2 more path rather than with a standalone library API. Inline modules `example.com/foo`, `example.com/internal` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `example.com/internal`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go list -test -deps`, `go list -test -deps foo_test.go`, `go list -test -deps vendor/example.com/foo/foo_test.go`, `! go list -test -deps ../foo_test.go`. Pass/fail is refined by `env GO111MODULE=on`, `cd foo`, `mkdir vendor/example.com/foo`, `cp foo_test.go vendor/example.com/foo`, `cp foo_test.go ../foo_test.go`, `stderr 'use of internal package'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
