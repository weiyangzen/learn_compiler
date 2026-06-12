# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_import_mod.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_import_mod`. It uses the script test harness to validate `go list` package and module reporting, missing-import resolution and package-to-module selection, module-aware test loading and caching; the lead scenario is: Test that GOPATH/pkg/mod is excluded

## Important APIs/data structures
The primary script-test API surface is `! go list mod/foo`, which drives the `go` command under the txtar-style harness. Key inline data structures and fixtures are `mod/foo/foo.go` defines package `foo`. Named entities under test include package `foo`.

## Control flow
The script drives the scenario in command order: `! go list mod/foo`. Between and after those commands it validates state with `env GO111MODULE=off`, `stderr 'disallowed import path'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `mod/foo/foo.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=off`. The scenario depends on inline fixture files `mod/foo/foo.go`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, missing-import resolution and package-to-module selection, module-aware test loading and caching path rather than with a standalone library API. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `! go list mod/foo`. Pass/fail is refined by `env GO111MODULE=off`, `stderr 'disallowed import path'`, which verify module listings, diagnostics, rewritten files, or existence checks.
