# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_tidy_indirect.txt

## Purpose
This script is a `cmd/go` behavior fixture for `mod_tidy_indirect`. It exercises module graph cleanup and requirement pruning, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 2 more through `go mod tidy`, using inline fixtures to pin the expected module-graph or package-loading outcome.

## Important APIs/data structures
The primary script-test API surface is `go mod tidy`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require`, `replace` directives. Key inline data structures and fixtures are `go.mod` declares module `example.com/tidy` with `go`, `require`, `replace` directives, `tidy.go` defines package `tidy` and imports `example.net/incomplete`, `example.net/toolow`, `incomplete/go.mod` declares module `example.net/incomplete` with `go` directives, `incomplete/incomplete.go` defines package `incomplete` and imports `example.net/indirect/newpkg`, and 7 more. Named entities under test include module `example.com/tidy`, module `example.net/incomplete`, module `example.net/toolow`, module `example.net/indirect`, import `example.net/indirect/newpkg`, import `example.net/indirect/oldpkg`, package `tidy`, package `incomplete`, and 3 more.

## Control flow
The script drives the scenario in command order: `go mod tidy`. Between and after those commands it validates state with `cp go.mod go.mod.orig`, `cmp go.mod go.mod.orig`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `tidy.go`, `incomplete/go.mod`, `incomplete/incomplete.go`, `toolow/go.mod`, `toolow/toolow.go`, and 5 more, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `tidy.go`, `incomplete/go.mod`, `incomplete/incomplete.go`, `toolow/go.mod`, `toolow/toolow.go`, `indirect.1/go.mod`, `indirect.1/oldpkg/oldpkg.go`, and 3 more. Harness-side dependencies include `cmp` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 2 more path rather than with a standalone library API. Inline modules `example.com/tidy`, `example.net/incomplete`, `example.net/toolow`, `example.net/indirect` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `example.net/indirect/newpkg`, `example.net/indirect/oldpkg`, which force the loader to cross module boundaries or query versions. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result.

## Test/build signals
Primary build/test signals come from `go mod tidy`. Pass/fail is refined by `cp go.mod go.mod.orig`, `cmp go.mod go.mod.orig`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
