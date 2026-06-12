# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_init_dep.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_init_dep`. It uses the script test harness to validate `go list` package and module reporting, `replace` directive rewriting and local module substitution, `go mod init` path inference and bootstrap behavior, and 2 more; the lead scenario is: go mod init should populate go.mod from Gopkg.lock

## Important APIs/data structures
The primary script-test API surface is `go mod init x`, `go list -m all`, `go mod init`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `replace`, `require` directives. Key inline data structures and fixtures are `x.go` defines package `x`, `Gopkg.lock` carries supporting fixture text beginning with `[[projects]]`, `y/Gopkg.lock` carries supporting fixture text beginning with `[[projects]]`, `y/y.go` defines package `y` and imports `y`, `z`, and 1 more. Named entities under test include module `y`, import `z`, package `x`, package `y`.

## Control flow
The script drives the scenario in command order: `go mod init x`, `go list -m all`, `go mod init`. Between and after those commands it validates state with `env GO111MODULE=on`, `env GOFLAGS=-mod=mod`, `stderr 'copying requirements from Gopkg.lock'`, `stdout 'rsc.io/sampler v1.0.0'`, `cd y`, `cmpenv go.mod go.mod.replace`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `x.go`, `Gopkg.lock`, `y/Gopkg.lock`, `y/y.go`, `y/go.mod.replace`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`, `GOFLAGS=-mod=mod`. The scenario depends on inline fixture files `x.go`, `Gopkg.lock`, `y/Gopkg.lock`, `y/y.go`, `y/go.mod.replace`. Harness-side dependencies include `stdout` assertions, `stderr` assertions, `cmpenv` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, `replace` directive rewriting and local module substitution, `go mod init` path inference and bootstrap behavior, and 2 more path rather than with a standalone library API. Inline modules `y` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `z`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go mod init x`, `go list -m all`, `go mod init`. Pass/fail is refined by `env GO111MODULE=on`, `env GOFLAGS=-mod=mod`, `stderr 'copying requirements from Gopkg.lock'`, `stdout 'rsc.io/sampler v1.0.0'`, `cd y`, `cmpenv go.mod go.mod.replace`, which verify module listings, diagnostics, rewritten files, or existence checks.
