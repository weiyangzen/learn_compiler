# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_sum_lookup.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_sum_lookup`. It uses the script test harness to validate module graph cleanup and requirement pruning, `go list` package and module reporting, module checksum lookup and `go.sum` maintenance, and 3 more; the lead scenario is: When we attempt to resolve an import that doesn't exist, we should not save hashes for downloaded modules. Verifies golang.org/issue/36260. TODO(golang.org/issue/26603): use 'go mod tidy -e' when implemented.

## Important APIs/data structures
The primary script-test API surface is `go list -e -mod=mod -tags=ignore ./noexist`, `go get ./exist`, `go mod tidy`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `go.mod` declares module `m` with `go` directives, `noexist/use.go` defines package `use` and imports `example.com/join/subpkg/noexist`, `exist/use.go` defines package `use` and imports `example.com/join/subpkg`. Named entities under test include module `m`, import `example.com/join/subpkg/noexist`, import `example.com/join/subpkg`, package `use`.

## Control flow
The script drives the scenario in command order: `go list -e -mod=mod -tags=ignore ./noexist`, `go get ./exist`, `go mod tidy`. Between and after those commands it validates state with `! exists go.sum`, `grep '^example.com/join v1.1.0 h1:' go.sum`, `! grep '^example.com/join/subpkg' go.sum`, `cp go.sum go.list.sum`, `cmp go.sum go.list.sum`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `noexist/use.go`, `exist/use.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `noexist/use.go`, `exist/use.go`. Harness-side dependencies include `grep` assertions, `cmp` assertions, `exists` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `go list` package and module reporting, module checksum lookup and `go.sum` maintenance, and 3 more path rather than with a standalone library API. Inline modules `m` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `example.com/join/subpkg/noexist`, `example.com/join/subpkg`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result.

## Test/build signals
Primary build/test signals come from `go list -e -mod=mod -tags=ignore ./noexist`, `go get ./exist`, `go mod tidy`. Pass/fail is refined by `! exists go.sum`, `grep '^example.com/join v1.1.0 h1:' go.sum`, `! grep '^example.com/join/subpkg' go.sum`, `cp go.sum go.list.sum`, `cmp go.sum go.list.sum`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
