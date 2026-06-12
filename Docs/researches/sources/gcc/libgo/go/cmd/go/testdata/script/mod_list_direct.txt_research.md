# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_list_direct.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_list_direct`. It uses the script test harness to validate `go list` package and module reporting, checksum database authentication and cache management, module checksum lookup and `go.sum` maintenance, and 3 more; the lead scenario is: golang.org/issue/33099: if an import path ends in a major-version suffix, ensure that 'direct' mode can resolve the package to the module. For a while, (*modfetch.codeRepo).Stat was not checking for a go.mod file, which would produce a hard error at the subsequent call to GoMod.

## Important APIs/data structures
The primary script-test API surface is `go get`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `go.mod` declares module `example.com` with `go` directives, `main.go` defines package `main` and imports `vcs-test.golang.org/git/v3pkg.git/v3`. Named entities under test include module `example.com`, import `vcs-test.golang.org/git/v3pkg.git/v3`, package `main`.

## Control flow
The script drives the scenario in command order: `go get`. Between and after those commands it validates state with `env GO111MODULE=on`, `env GOPROXY=direct`, `env GOSUMDB=off`, `[!net] skip`, `[!exec:git] skip`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `main.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`, `GOPROXY=direct`, `GOSUMDB=off`. The scenario depends on inline fixture files `go.mod`, `main.go`.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, checksum database authentication and cache management, module checksum lookup and `go.sum` maintenance, and 3 more path rather than with a standalone library API. Inline modules `example.com` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `vcs-test.golang.org/git/v3pkg.git/v3`, which force the loader to cross module boundaries or query versions.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result.

## Test/build signals
Primary build/test signals come from `go get`. Pass/fail is refined by `env GO111MODULE=on`, `env GOPROXY=direct`, `env GOSUMDB=off`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
