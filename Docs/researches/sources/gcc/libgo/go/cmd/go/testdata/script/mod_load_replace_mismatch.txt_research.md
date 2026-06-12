# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_load_replace_mismatch.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_load_replace_mismatch`. It uses the script test harness to validate `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, module-aware test loading and caching, and 1 more; the lead scenario is: If a replacement module declares a module path different from both the original module and its location, report an error with all three paths. In particular, the "required as" path should be the original. Verifies golang.org/issue/38220.

## Important APIs/data structures
The primary script-test API surface is `! go mod download`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `require`, `replace`, `go` directives. Key inline data structures and fixtures are `go.mod` declares module `m` with `require`, `replace` directives, `use.go` defines package `use` and imports `rsc.io/quote`, `want` carries supporting fixture text beginning with `go: rsc.io/quote@v1.5.2 (replaced by example.com/quote@v1.5.`. Named entities under test include module `m`, import `rsc.io/quote`, package `use`.

## Control flow
The script drives the scenario in command order: `! go mod download`. Between and after those commands it validates state with `cmp stderr want`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `use.go`, `want`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `use.go`, `want`. Harness-side dependencies include `cmp` assertions.

## Integration points
The script integrates with `cmd/go`'s `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, module-aware test loading and caching, and 1 more path rather than with a standalone library API. Inline modules `m` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `rsc.io/quote`, which force the loader to cross module boundaries or query versions.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `! go mod download`. Pass/fail is refined by `cmp stderr want`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
