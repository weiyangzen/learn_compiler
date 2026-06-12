# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_load_badmod.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_load_badmod`. It uses the script test harness to validate `go list` package and module reporting, `replace` directive rewriting and local module substitution, module-aware test loading and caching, and 1 more; the lead scenario is: Unknown lines should be ignored in dependency go.mod files.

## Important APIs/data structures
The primary script-test API surface is `go list -m -mod=mod all`, `! go list -m -mod=mod all`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `require`, `replace` directives. Key inline data structures and fixtures are `go.mod` declares module `m` with `require` directives, `go.mod.bad` carries supporting fixture text beginning with `module m`, `go.mod.usesub` carries supporting fixture text beginning with `module m`, `sub/go.mod` declares module `sub`. Named entities under test include module `m`, module `sub`.

## Control flow
The script drives the scenario in command order: `go list -m -mod=mod all`, `go list -m -mod=mod all`, `! go list -m -mod=mod all`. Between and after those commands it validates state with `cp go.mod go.mod.usesub`, `cp go.mod.bad go.mod`, `stderr 'unknown directive: hello'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `go.mod.bad`, `go.mod.usesub`, `sub/go.mod`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `go.mod.bad`, `go.mod.usesub`, `sub/go.mod`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, `replace` directive rewriting and local module substitution, module-aware test loading and caching, and 1 more path rather than with a standalone library API. Inline modules `m`, `sub` act as the upstream and downstream graph nodes that `cmd/go` resolves. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go list -m -mod=mod all`, `go list -m -mod=mod all`, `! go list -m -mod=mod all`. Pass/fail is refined by `cp go.mod go.mod.usesub`, `cp go.mod.bad go.mod`, `stderr 'unknown directive: hello'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
