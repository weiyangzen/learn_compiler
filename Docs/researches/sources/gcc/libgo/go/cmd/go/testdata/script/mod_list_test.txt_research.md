# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_list_test.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_list_test`. It uses the script test harness to validate `go list` package and module reporting, missing-import resolution and package-to-module selection, module-aware test loading and caching; the lead scenario is: go list -compiled -test must handle test-only packages golang.org/issue/27097.

## Important APIs/data structures
The primary script-test API surface is `go list -compiled -test`, `go list -test -f '{{.ImportPath}}{{with .Module}}: {{.Path}}{{end}}'`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module` directives. Key inline data structures and fixtures are `go.mod` declares module `m`, `x_test.go` defines package `x` and imports `testing`, `x_x_test.go` defines package `x_test` and imports `testing`. Named entities under test include module `m`, import `testing`, package `x`, package `x_test`.

## Control flow
The script drives the scenario in command order: `go list -compiled -test`, `go list -test -f '{{.ImportPath}}{{with .Module}}: {{.Path}}{{end}}'`. Between and after those commands it validates state with `env GO111MODULE=on`, `stdout -count=4 '^.' # 4 lines`, `stdout '^m$'`, `stdout '^m\.test$'`, `stdout '^m \[m\.test\]$'`, `stdout '^m_test \[m\.test\]$'`, `stdout -count=4 '^.' # 4 lines`, `stdout '^m: m$'`, `stdout '^m\.test: m$'`, `stdout '^m \[m\.test\]: m$'`, and 1 more, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `x_test.go`, `x_x_test.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod`, `x_test.go`, `x_x_test.go`. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, missing-import resolution and package-to-module selection, module-aware test loading and caching path rather than with a standalone library API. Inline modules `m` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `testing`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior.

## Test/build signals
Primary build/test signals come from `go list -compiled -test`, `go list -test -f '{{.ImportPath}}{{with .Module}}: {{.Path}}{{end}}'`. Pass/fail is refined by `env GO111MODULE=on`, `stdout -count=4 '^.' # 4 lines`, `stdout '^m$'`, `stdout '^m\.test$'`, `stdout '^m \[m\.test\]$'`, `stdout '^m_test \[m\.test\]$'`, `stdout -count=4 '^.' # 4 lines`, `stdout '^m: m$'`, `stdout '^m\.test: m$'`, `stdout '^m \[m\.test\]: m$'`, and 1 more, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
