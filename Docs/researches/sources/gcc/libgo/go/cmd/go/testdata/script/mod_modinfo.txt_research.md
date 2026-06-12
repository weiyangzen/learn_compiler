# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_modinfo.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_modinfo`. It uses the script test harness to validate module graph cleanup and requirement pruning, `replace` directive rewriting and local module substitution, module checksum lookup and `go.sum` maintenance, and 4 more; the lead scenario is: Test to ensure runtime/debug.ReadBuildInfo parses the modinfo embedded in a binary by the go tool when module is enabled.

## Important APIs/data structures
The primary script-test API surface is `go mod edit -require=rsc.io/quote@v1.5.2`, `go mod edit -replace=rsc.io/quote@v1.5.2=rsc.io/quote@v1.0.0`, `go mod tidy # populate go.sum`, `go build`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module` directives. Key inline data structures and fixtures are `x/go.mod` declares module `x`, `x/lib/lib.go` defines package `lib` and imports `runtime/debug`, `failed debug.ReadBuildInfo`, `mod`, `dep`, `=>`, `x/main.go` defines package `main` and imports `rsc.io/quote`, `x/lib`, `x/unused/main.go` defines package `main` and imports `bytes`, `encoding/hex`, `log`, `os`, `rsc.io/quote`, and 3 more. Named entities under test include module `x`, import `runtime/debug`, package `lib`, package `main`.

## Control flow
The script drives the scenario in command order: `go mod edit -require=rsc.io/quote@v1.5.2`, `go mod edit -replace=rsc.io/quote@v1.5.2=rsc.io/quote@v1.0.0`, `go mod tidy # populate go.sum`, `go build`, `go build`. Between and after those commands it validates state with `env GO111MODULE=on`, `[gccgo] skip`, `cd x`, `exec ./x$GOEXE`, `stderr 'mod\s+x\s+\(devel\)'`, `stderr 'dep\s+rsc.io/quote\s+v1.5.2\s+'`, `stderr '=>\s+rsc.io/quote\s+v1.0.0\s+h1:'`, `stderr 'Hello, world.'`, `[short] skip`, `cd unused`, and 1 more, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `x/go.mod`, `x/lib/lib.go`, `x/main.go`, `x/unused/main.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `x/go.mod`, `x/lib/lib.go`, `x/main.go`, `x/unused/main.go`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `replace` directive rewriting and local module substitution, module checksum lookup and `go.sum` maintenance, and 4 more path rather than with a standalone library API. Inline modules `x` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `runtime/debug`, which force the loader to cross module boundaries or query versions. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go mod edit -require=rsc.io/quote@v1.5.2`, `go mod edit -replace=rsc.io/quote@v1.5.2=rsc.io/quote@v1.0.0`, `go mod tidy # populate go.sum`, `go build`, `go build`. Pass/fail is refined by `env GO111MODULE=on`, `cd x`, `exec ./x$GOEXE`, `stderr 'mod\s+x\s+\(devel\)'`, `stderr 'dep\s+rsc.io/quote\s+v1.5.2\s+'`, `stderr '=>\s+rsc.io/quote\s+v1.0.0\s+h1:'`, `stderr 'Hello, world.'`, `cd unused`, `exec ./unused$GOEXE`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
