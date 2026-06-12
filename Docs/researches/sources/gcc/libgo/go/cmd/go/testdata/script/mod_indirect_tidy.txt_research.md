# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_indirect_tidy.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_indirect_tidy`. It uses the script test harness to validate module graph cleanup and requirement pruning, `go list` package and module reporting, `replace` directive rewriting and local module substitution, and 4 more; the lead scenario is: golang.org/issue/31248: loading the build list must not add explicit entries for indirect dependencies already implied by older-than-selected versions already in the build list.

## Important APIs/data structures
The primary script-test API surface is `go mod tidy`, `go list -m all`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require`, `replace` directives. Key inline data structures and fixtures are `go.mod.orig` carries supporting fixture text beginning with `module main`, `main.go` defines package `main` and imports `a`, `a/go.mod` declares module `a` with `go`, `require` directives, `a/a.go` defines package `a`, and 4 more. Named entities under test include module `main`, module `a`, module `b`, module `x`, module `i`, import `a`, package `main`, package `a`.

## Control flow
The script drives the scenario in command order: `go mod tidy`, `go list -m all`. Between and after those commands it validates state with `env GO111MODULE=on`, `cp go.mod.orig go.mod`, `cmp go.mod go.mod.orig`, `cp go.mod.orig go.mod`, `cmp go.mod go.mod.orig`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod.orig`, `main.go`, `a/go.mod`, `a/a.go`, `b/go.mod`, `x1/go.mod`, and 2 more, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod.orig`, `main.go`, `a/go.mod`, `a/a.go`, `b/go.mod`, `x1/go.mod`, `x2/go.mod`, `i/go.mod`. Harness-side dependencies include `cmp` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `go list` package and module reporting, `replace` directive rewriting and local module substitution, and 4 more path rather than with a standalone library API. Inline modules `main`, `a`, `b`, `x`, `i` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `a`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result.

## Test/build signals
Primary build/test signals come from `go mod tidy`, `go list -m all`. Pass/fail is refined by `env GO111MODULE=on`, `cp go.mod.orig go.mod`, `cmp go.mod go.mod.orig`, `cp go.mod.orig go.mod`, `cmp go.mod go.mod.orig`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
