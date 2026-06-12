# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_indirect_main.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_indirect_main`. It uses the script test harness to validate `go list` package and module reporting, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 2 more; the lead scenario is: Regression test for golang.org/issue/29773: 'go list -m' was not following dependencies through older versions of the main module.

## Important APIs/data structures
The primary script-test API surface is `go list -f '{{with .Module}}{{.Path}}{{with .Version}} {{.}}{{end}}{{end}}' all`, `go list -m all`, `go mod graph`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `replace`, `require` directives. Key inline data structures and fixtures are `go.mod` declares module `golang.org/issue/root` with `go`, `replace`, `require` directives, `root.go` defines package `root` and imports `golang.org/issue/mirror`, `mirror-v0.1.0/go.mod` declares module `golang.org/issue/mirror` with `require` directives, `mirror-v0.1.0/mirror.go` defines package `mirror` and imports `golang.org/issue/pkg`, and 6 more. Named entities under test include module `golang.org/issue/root`, module `golang.org/issue/mirror`, module `golang.org/issue/pkg`, import `golang.org/issue/mirror`, import `golang.org/issue/pkg`, package `root`, package `mirror`, package `pkg`.

## Control flow
The script drives the scenario in command order: `go list -f '{{with .Module}}{{.Path}}{{with .Version}} {{.}}{{end}}{{end}}' all`, `go list -m all`, `go mod graph`. Between and after those commands it validates state with `env GO111MODULE=on`, `cmp stdout pkgmods.txt`, `cmp stdout mods.txt`, `cmp stdout graph.txt`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `root.go`, `mirror-v0.1.0/go.mod`, `mirror-v0.1.0/mirror.go`, `pkg-v0.1.0/go.mod`, `pkg-v0.1.0/pkg.go`, and 4 more, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod`, `root.go`, `mirror-v0.1.0/go.mod`, `mirror-v0.1.0/mirror.go`, `pkg-v0.1.0/go.mod`, `pkg-v0.1.0/pkg.go`, `root-v0.1.0/go.mod`, `pkgmods.txt`, and 2 more. Harness-side dependencies include `cmp` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 2 more path rather than with a standalone library API. Inline modules `golang.org/issue/root`, `golang.org/issue/mirror`, `golang.org/issue/pkg` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `golang.org/issue/mirror`, `golang.org/issue/pkg`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go list -f '{{with .Module}}{{.Path}}{{with .Version}} {{.}}{{end}}{{end}}' all`, `go list -m all`, `go mod graph`. Pass/fail is refined by `env GO111MODULE=on`, `cmp stdout pkgmods.txt`, `cmp stdout mods.txt`, `cmp stdout graph.txt`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
