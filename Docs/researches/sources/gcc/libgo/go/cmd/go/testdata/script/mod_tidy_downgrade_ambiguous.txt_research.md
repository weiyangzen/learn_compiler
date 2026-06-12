# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_tidy_downgrade_ambiguous.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_tidy_downgrade_ambiguous`. It uses the script test harness to validate module graph cleanup and requirement pruning, `go list` package and module reporting, `replace` directive rewriting and local module substitution, and 4 more; the lead scenario is: Verifies golang.org/issue/47738.

## Important APIs/data structures
The primary script-test API surface is `go list -m -f '{{.Path}}@{{.Version}}{{if .Indirect}} indirect{{end}}' all`, `go list -e all`, `go mod tidy`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require`, `replace` directives. Key inline data structures and fixtures are `go.mod` declares module `use` with `go`, `require`, `replace` directives, `go.sum` carries supporting fixture text beginning with `golang.org/x/text v0.0.0-20170915032832-14c0d48ead0c h1:pvCb`, `use.go` defines package `use` and imports `old-indirect/empty`, `rsc.io/quote/v3`, `old-indirect/empty/empty.go` defines package `empty`, and 2 more. Named entities under test include module `use`, module `old-indirect`, package `use`, package `empty`.

## Control flow
The script drives the scenario in command order: `go list -m -f '{{.Path}}@{{.Version}}{{if .Indirect}} indirect{{end}}' all`, `go list -e all`, `go mod tidy`, `go list -m -f '{{.Path}}@{{.Version}}{{if .Indirect}} indirect{{end}}' all`. Between and after those commands it validates state with `stdout '^rsc.io/quote@v1.5.2$'`, `! stdout 'rsc.io/quote/v3'`, `! stdout '^rsc.io/quote$'`, `stdout '^rsc.io/quote@v1.5.2 indirect$'`, `stdout '^rsc.io/quote/v3@v3.0.0$'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `go.sum`, `use.go`, `old-indirect/empty/empty.go`, `old-indirect/go.mod`, `old-indirect/go.sum`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `go.sum`, `use.go`, `old-indirect/empty/empty.go`, `old-indirect/go.mod`, `old-indirect/go.sum`. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `go list` package and module reporting, `replace` directive rewriting and local module substitution, and 4 more path rather than with a standalone library API. Inline modules `use`, `old-indirect` act as the upstream and downstream graph nodes that `cmd/go` resolves. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go list -m -f '{{.Path}}@{{.Version}}{{if .Indirect}} indirect{{end}}' all`, `go list -e all`, `go mod tidy`, `go list -m -f '{{.Path}}@{{.Version}}{{if .Indirect}} indirect{{end}}' all`. Pass/fail is refined by `stdout '^rsc.io/quote@v1.5.2$'`, `! stdout 'rsc.io/quote/v3'`, `! stdout '^rsc.io/quote$'`, `stdout '^rsc.io/quote@v1.5.2 indirect$'`, `stdout '^rsc.io/quote/v3@v3.0.0$'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
