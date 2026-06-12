# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_tidy.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_tidy`. It uses the script test harness to validate module graph cleanup and requirement pruning, `go list` package and module reporting, `replace` directive rewriting and local module substitution, and 2 more; the lead scenario is: tidy removes unused y, but everything else is used

## Important APIs/data structures
The primary script-test API surface is `go mod tidy -v`, `go list -m all`, `go mod tidy`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require`, `replace` directives. Key inline data structures and fixtures are `go.mod` declares module `m` with `go`, `require`, `replace` directives, `m.go` defines package `m` and imports `x.1`, `z.1/sub`, `w/go.mod` declares module `w`, `w/w.go` defines package `w`, and 6 more. Named entities under test include module `m`, module `w`, module `x`, module `y`, module `z`, module `triv`, import `x.1`, import `z.1/sub`, and 5 more.

## Control flow
The script drives the scenario in command order: `go mod tidy -v`, `go list -m all`, `go mod tidy`. Between and after those commands it validates state with `env GO111MODULE=on`, `stderr '^unused y.1'`, `! stderr '^unused [^y]'`, `grep 'go 1.10' go.mod`, `! stdout '^y'`, `stdout '^w.1 v1.2.0'`, `stdout '^z.1 v1.2.0'`, `cd triv`, `! grep 'go ' go.mod`, `grep 'go ' go.mod`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `m.go`, `w/go.mod`, `w/w.go`, `x/go.mod`, `x/x.go`, and 4 more, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod`, `m.go`, `w/go.mod`, `w/w.go`, `x/go.mod`, `x/x.go`, `y/go.mod`, `z/go.mod`, and 2 more. Harness-side dependencies include `stdout` assertions, `stderr` assertions, `grep` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `go list` package and module reporting, `replace` directive rewriting and local module substitution, and 2 more path rather than with a standalone library API. Inline modules `m`, `w`, `x`, `y`, `z`, `triv` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `x.1`, `z.1/sub`, `w.1`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go mod tidy -v`, `go list -m all`, `go mod tidy`. Pass/fail is refined by `env GO111MODULE=on`, `stderr '^unused y.1'`, `! stderr '^unused [^y]'`, `grep 'go 1.10' go.mod`, `! stdout '^y'`, `stdout '^w.1 v1.2.0'`, `stdout '^z.1 v1.2.0'`, `cd triv`, `! grep 'go ' go.mod`, `grep 'go ' go.mod`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
