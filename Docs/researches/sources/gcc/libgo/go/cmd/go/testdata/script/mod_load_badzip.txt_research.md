# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_load_badzip.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_load_badzip`. It uses the script test harness to validate module-aware test loading and caching, module zip and metadata loading failure paths; the lead scenario is: Zip files with unexpected file names inside should be rejected.

## Important APIs/data structures
The primary script-test API surface is `! go get rsc.io/badzip`, `go mod edit -require rsc.io/badzip@v1.0.0`, `! go build -mod=mod rsc.io/badzip`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module` directives. Key inline data structures and fixtures are `go.mod` declares module `m`. Named entities under test include module `m`.

## Control flow
The script drives the scenario in command order: `! go get rsc.io/badzip`, `go mod edit -require rsc.io/badzip@v1.0.0`, `! go build -mod=mod rsc.io/badzip`. Between and after those commands it validates state with `env GO111MODULE=on`, `stderr 'zip for rsc.io/badzip@v1.0.0 has unexpected file rsc.io/badzip@v1.0.0.txt'`, `! grep rsc.io/badzip go.mod`, `stderr 'zip for rsc.io/badzip@v1.0.0 has unexpected file rsc.io/badzip@v1.0.0.txt'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod`. Harness-side dependencies include `stderr` assertions, `grep` assertions.

## Integration points
The script integrates with `cmd/go`'s module-aware test loading and caching, module zip and metadata loading failure paths path rather than with a standalone library API. Inline modules `m` act as the upstream and downstream graph nodes that `cmd/go` resolves.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `! go get rsc.io/badzip`, `go mod edit -require rsc.io/badzip@v1.0.0`, `! go build -mod=mod rsc.io/badzip`. Pass/fail is refined by `env GO111MODULE=on`, `stderr 'zip for rsc.io/badzip@v1.0.0 has unexpected file rsc.io/badzip@v1.0.0.txt'`, `! grep rsc.io/badzip go.mod`, `stderr 'zip for rsc.io/badzip@v1.0.0 has unexpected file rsc.io/badzip@v1.0.0.txt'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
