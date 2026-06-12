# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_symlink_dotgo.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_symlink_dotgo`. It uses the script test harness to validate `go list` package and module reporting, symlink normalization in module loading, module-aware test loading and caching; the lead scenario is: Issue #39841: symlinks to directories should be ignored, not treated as source files.

## Important APIs/data structures
The primary script-test API surface is `go list -f '{{range .GoFiles}}{{.}}{{"\n"}}{{end}}' .`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `go.mod` declares module `example.com` with `go` directives, `p.go` defines package `p`, `dir/README.txt` carries supporting fixture text beginning with `This file exists to ensure that dir is a directory.`. Named entities under test include module `example.com`, package `p`.

## Control flow
The script drives the scenario in command order: `go list -f '{{range .GoFiles}}{{.}}{{"\n"}}{{end}}' .`. Between and after those commands it validates state with `env GO111MODULE=on`, `[!symlink] skip`, `symlink dir.go -> dir`, `stdout 'p\.go$'`, `! stdout 'dir\.go$'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `p.go`, `dir/README.txt`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`. The scenario depends on inline fixture files `go.mod`, `p.go`, `dir/README.txt`. Harness-side dependencies include `stdout` assertions. The case also relies on filesystem symlink behavior being visible to the script harness.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, symlink normalization in module loading, module-aware test loading and caching path rather than with a standalone library API. Inline modules `example.com` act as the upstream and downstream graph nodes that `cmd/go` resolves. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Symlink normalization is platform-sensitive, especially when path canonicalization and module root detection interact.

## Test/build signals
Primary build/test signals come from `go list -f '{{range .GoFiles}}{{.}}{{"\n"}}{{end}}' .`. Pass/fail is refined by `env GO111MODULE=on`, `symlink dir.go -> dir`, `stdout 'p\.go$'`, `! stdout 'dir\.go$'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
