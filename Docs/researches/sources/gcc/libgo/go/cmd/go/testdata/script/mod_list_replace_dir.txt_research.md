# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_list_replace_dir.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_list_replace_dir`. It uses the script test harness to validate `go list` package and module reporting, `replace` directive rewriting and local module substitution, module checksum lookup and `go.sum` maintenance, and 3 more; the lead scenario is: Test that "go list" succeeds when given a directory in a replacement module within the module cache. Verifies golang.org/issue/29548

## Important APIs/data structures
The primary script-test API surface is `go get`, `go mod download rsc.io/quote@v1.5.2`, `! go list $GOPATH/pkg/mod/rsc.io/quote@v1.5.2`, `go list $GOPATH/pkg/mod/rsc.io/quote@v1.5.1`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `require`, `replace` directives. Key inline data structures and fixtures are `go.mod` declares module `example.com/quoter` with `require`, `replace` directives, `use.go` defines package `use` and imports `rsc.io/quote`. Named entities under test include module `example.com/quoter`, import `rsc.io/quote`, package `use`.

## Control flow
The script drives the scenario in command order: `go get`, `go mod download rsc.io/quote@v1.5.2`, `! go list $GOPATH/pkg/mod/rsc.io/quote@v1.5.2`, `go list $GOPATH/pkg/mod/rsc.io/quote@v1.5.1`. Between and after those commands it validates state with `stderr '^directory ..[/\\]pkg[/\\]mod[/\\]rsc.io[/\\]quote@v1.5.2 outside main module or its selected dependencies$'`, `stdout 'rsc.io/quote'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `use.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `use.go`. Harness-side dependencies include `stdout` assertions, `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, `replace` directive rewriting and local module substitution, module checksum lookup and `go.sum` maintenance, and 3 more path rather than with a standalone library API. Inline modules `example.com/quoter` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `rsc.io/quote`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go get`, `go mod download rsc.io/quote@v1.5.2`, `! go list $GOPATH/pkg/mod/rsc.io/quote@v1.5.2`, `go list $GOPATH/pkg/mod/rsc.io/quote@v1.5.1`. Pass/fail is refined by `stderr '^directory ..[/\\]pkg[/\\]mod[/\\]rsc.io[/\\]quote@v1.5.2 outside main module or its selected dependencies$'`, `stdout 'rsc.io/quote'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
