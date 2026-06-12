# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_permissions.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_permissions`. It uses the script test harness to validate module checksum lookup and `go.sum` maintenance, missing-import resolution and package-to-module selection, module-aware test loading and caching, and 1 more; the lead scenario is: Regression test for golang.org/issue/34634: permissions for the go.sum and go.mod files should be preserved when overwriting them.

## Important APIs/data structures
The primary script-test API surface is `go mod edit -module=golang.org/issue/34634`, `go get`, `go run .`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require` directives. Key inline data structures and fixtures are `read_perm.go` defines package `main` and imports `fmt`, `os`, `rsc.io/sampler`, `go.mod`, `go.sum`, and 2 more, `go.mod` declares module `TODO` with `go` directives, `go.sum` is an empty supporting fixture, `go.mod.want` carries supporting fixture text beginning with `module golang.org/issue/34634`, and 1 more. Named entities under test include module `TODO`, module `golang.org/issue/34634`, package `main`.

## Control flow
The script drives the scenario in command order: `go mod edit -module=golang.org/issue/34634`, `go get`, `go run .`. Between and after those commands it validates state with `env GO111MODULE=on`, `[short] skip`, `[windows] skip`, `[plan9] skip`, `chmod 0640 go.mod`, `chmod 0604 go.sum`, `cmp go.mod go.mod.want`, `cmp go.sum go.sum.want`, `stdout 'go.mod: 0640'`, `stdout 'go.sum: 0604'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `read_perm.go`, `go.mod`, `go.sum`, `go.mod.want`, `go.sum.want`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `read_perm.go`, `go.mod`, `go.sum`, `go.mod.want`, `go.sum.want`. Harness-side dependencies include `stdout` assertions, `cmp` assertions. Permissions handling is part of the dependency surface because the script toggles or inspects file modes.

## Integration points
The script integrates with `cmd/go`'s module checksum lookup and `go.sum` maintenance, missing-import resolution and package-to-module selection, module-aware test loading and caching, and 1 more path rather than with a standalone library API. Inline modules `TODO`, `golang.org/issue/34634` act as the upstream and downstream graph nodes that `cmd/go` resolves. Executable package selection is part of the integration surface because the script asks `cmd/go` to resolve runnable packages by path and version.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Readonly and permission scenarios can vary across filesystems, making them vulnerable to environment-specific failures.

## Test/build signals
Primary build/test signals come from `go mod edit -module=golang.org/issue/34634`, `go get`, `go run .`. Pass/fail is refined by `env GO111MODULE=on`, `chmod 0640 go.mod`, `chmod 0604 go.sum`, `cmp go.mod go.mod.want`, `cmp go.sum go.sum.want`, `stdout 'go.mod: 0640'`, `stdout 'go.sum: 0604'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
