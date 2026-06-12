# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_local_replace.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_local_replace`. It uses the script test harness to validate `go list` package and module reporting, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 1 more; the lead scenario is: Test that local replacements work even with dummy module names. golang.org/issue/24100.

## Important APIs/data structures
The primary script-test API surface is `go list -f '{{.Dir}}' zz`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `require`, `replace` directives. Key inline data structures and fixtures are `x/y/go.mod` declares module `x/y` with `require`, `replace` directives, `x/y/y.go` defines package `y` and imports `zz`, `x/z/go.mod` declares module `x/z`, `x/z/z.go` defines package `z`. Named entities under test include module `x/y`, module `x/z`, import `zz`, package `y`, package `z`.

## Control flow
The script drives the scenario in command order: `go list -f '{{.Dir}}' zz`. Between and after those commands it validates state with `env GO111MODULE=on`, `cd x/y`, `stdout x[/\\]z$`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `x/y/go.mod`, `x/y/y.go`, `x/z/go.mod`, `x/z/z.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `x/y/go.mod`, `x/y/y.go`, `x/z/go.mod`, `x/z/z.go`. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 1 more path rather than with a standalone library API. Inline modules `x/y`, `x/z` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `zz`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go list -f '{{.Dir}}' zz`. Pass/fail is refined by `env GO111MODULE=on`, `cd x/y`, `stdout x[/\\]z$`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
