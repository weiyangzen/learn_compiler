# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_list_compiled_concurrent.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_list_compiled_concurrent`. It uses the script test harness to validate `go list` package and module reporting, missing-import resolution and package-to-module selection, module-aware test loading and caching, and 1 more; the lead scenario is: Regression test for golang.org/issue/29667: spurious 'failed to cache compiled Go files' errors. This test failed reliably when run with -count=10 on a Linux workstation.

## Important APIs/data structures
The primary script-test API surface is `go list -json -compiled -test=false -export=false -deps=true -- . &`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module` directives. Key inline data structures and fixtures are `go.mod` declares module `sandbox/bar`, `bar.go` defines package `bar` and imports `C`. Named entities under test include module `sandbox/bar`, import `C`, package `bar`.

## Control flow
The script drives the scenario in command order: `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, and 12 more. Between and after those commands it validates state with `env GO111MODULE=on`, `[short] skip`, `[!cgo] skip`, `env GOCACHE=$WORK/gocache`, `mkdir $GOCACHE`, `wait`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `bar.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`, `GOCACHE=$WORK/gocache`. The scenario depends on inline fixture files `go.mod`, `bar.go`.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, missing-import resolution and package-to-module selection, module-aware test loading and caching, and 1 more path rather than with a standalone library API. Inline modules `sandbox/bar` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `C`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result.

## Test/build signals
Primary build/test signals come from `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, `go list -json -compiled -test=false -export=false -deps=true -- . &`, and 12 more. Pass/fail is refined by `env GO111MODULE=on`, `env GOCACHE=$WORK/gocache`, `mkdir $GOCACHE`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
