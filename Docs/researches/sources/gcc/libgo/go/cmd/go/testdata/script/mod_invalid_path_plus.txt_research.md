# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_invalid_path_plus.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_invalid_path_plus`. It uses the script test harness to validate `go list` package and module reporting, `replace` directive rewriting and local module substitution, module-aware test loading and caching; the lead scenario is: https://golang.org/issue/44776 The '+' character should be disallowed in module paths, but allowed in package paths within valid modules.

## Important APIs/data structures
The primary script-test API surface is `go get example.net/cmd`, `go list example.net/cmd/x++`, `! go list -versions -m 'example.net/bad++'`, `go get example.net/cmd/x++`, `go list -m example.net/cmd`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `replace` directives. Key inline data structures and fixtures are `go.mod.orig` carries supporting fixture text beginning with `module example.com/m`, `cmd/go.mod` declares module `example.net/cmd` with `go` directives, `cmd/x++/main.go` defines package `main`. Named entities under test include module `example.com/m`, module `example.net/cmd`, package `main`.

## Control flow
The script drives the scenario in command order: `go get example.net/cmd`, `go list example.net/cmd/x++`, `! go list -versions -m 'example.net/bad++'`, `go get example.net/cmd/x++`, `go list -m example.net/cmd`. Between and after those commands it validates state with `cp go.mod.orig go.mod`, `stderr '^go: malformed module path "example.net/bad\+\+": invalid char ''\+''$'`, `cp go.mod.orig go.mod`, `stdout '^example.net/cmd v0.0.0-00010101000000-000000000000 => ./cmd$'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod.orig`, `cmd/go.mod`, `cmd/x++/main.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod.orig`, `cmd/go.mod`, `cmd/x++/main.go`. Harness-side dependencies include `stdout` assertions, `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, `replace` directive rewriting and local module substitution, module-aware test loading and caching path rather than with a standalone library API. Inline modules `example.com/m`, `example.net/cmd` act as the upstream and downstream graph nodes that `cmd/go` resolves. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior.

## Test/build signals
Primary build/test signals come from `go get example.net/cmd`, `go list example.net/cmd/x++`, `! go list -versions -m 'example.net/bad++'`, `go get example.net/cmd/x++`, `go list -m example.net/cmd`. Pass/fail is refined by `cp go.mod.orig go.mod`, `stderr '^go: malformed module path "example.net/bad\+\+": invalid char ''\+''$'`, `cp go.mod.orig go.mod`, `stdout '^example.net/cmd v0.0.0-00010101000000-000000000000 => ./cmd$'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
