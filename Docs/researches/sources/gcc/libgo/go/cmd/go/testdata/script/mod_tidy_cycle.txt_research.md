# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_tidy_cycle.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_tidy_cycle`. It uses the script test harness to validate module graph cleanup and requirement pruning, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 2 more; the lead scenario is: Regression test for https://golang.org/issue/34086: 'go mod tidy' produced different go.mod file from other subcommands when certain kinds of cycles were present in the build graph.

## Important APIs/data structures
The primary script-test API surface is `go mod tidy`, `go mod graph`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `replace`, `require` directives. Key inline data structures and fixtures are `go.mod` declares module `root` with `go`, `replace`, `require` directives, `main.go` defines package `main` and imports `a`, `a1/go.mod` declares module `a` with `go`, `require` directives, `a1/a.go` defines package `a` and imports `c`, and 5 more. Named entities under test include module `root`, module `a`, module `b`, module `c`, import `a`, import `c`, package `main`, package `a`, and 1 more.

## Control flow
The script drives the scenario in command order: `go mod tidy`, `go mod graph`. Between and after those commands it validates state with `env GO111MODULE=on`, `cp go.mod go.mod.orig`, `cmp go.mod go.mod.orig`, `cmp go.mod go.mod.orig`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `main.go`, `a1/go.mod`, `a1/a.go`, `b1/go.mod`, `b2/go.mod`, and 3 more, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod`, `main.go`, `a1/go.mod`, `a1/a.go`, `b1/go.mod`, `b2/go.mod`, `c1/go.mod`, `c2/c.go`, and 1 more. Harness-side dependencies include `cmp` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 2 more path rather than with a standalone library API. Inline modules `root`, `a`, `b`, `c` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `a`, `c`, which force the loader to cross module boundaries or query versions. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior.

## Test/build signals
Primary build/test signals come from `go mod tidy`, `go mod graph`. Pass/fail is refined by `env GO111MODULE=on`, `cp go.mod go.mod.orig`, `cmp go.mod go.mod.orig`, `cmp go.mod go.mod.orig`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
