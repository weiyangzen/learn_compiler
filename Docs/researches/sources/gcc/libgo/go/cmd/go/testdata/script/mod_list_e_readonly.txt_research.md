# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_list_e_readonly.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_list_e_readonly`. It uses the script test harness to validate `go list` package and module reporting, missing-import resolution and package-to-module selection, read-only module metadata handling, and 1 more; the lead scenario is: 'go list -mod=readonly -e should attribute errors to individual missing packages. Verifies golang.org/issue/34829.

## Important APIs/data structures
The primary script-test API surface is `go list -mod=readonly -e -deps -f '{{if .Error}}{{.ImportPath}}: {{.Error}}{{end}}' .`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `go.mod` declares module `example.com/m` with `go` directives, `use.go` defines package `use` and imports `example.com/missing`. Named entities under test include module `example.com/m`, import `example.com/missing`, package `use`.

## Control flow
The script drives the scenario in command order: `go list -mod=readonly -e -deps -f '{{if .Error}}{{.ImportPath}}: {{.Error}}{{end}}' .`. Between and after those commands it validates state with `stdout 'example.com/missing: use.go:3:8: cannot find module providing package example.com/missing: import lookup disabled by -mod=readonly'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `use.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `use.go`. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, missing-import resolution and package-to-module selection, read-only module metadata handling, and 1 more path rather than with a standalone library API. Inline modules `example.com/m` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `example.com/missing`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Readonly and permission scenarios can vary across filesystems, making them vulnerable to environment-specific failures.

## Test/build signals
Primary build/test signals come from `go list -mod=readonly -e -deps -f '{{if .Error}}{{.ImportPath}}: {{.Error}}{{end}}' .`. Pass/fail is refined by `stdout 'example.com/missing: use.go:3:8: cannot find module providing package example.com/missing: import lookup disabled by -mod=readonly'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
