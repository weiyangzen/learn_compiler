# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_missing_repo.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_missing_repo`. It uses the script test harness to validate checksum database authentication and cache management, module checksum lookup and `go.sum` maintenance, module proxy transport, fallback, and error handling, and 3 more; the lead scenario is: Regression test for golang.org/issue/34094: modules hosted within gitlab.com subgroups could not be fetched because the server returned bogus go-import tags for prefixes of the module path.

## Important APIs/data structures
The primary script-test API surface is `! go mod download vcs-test.golang.org/go/missingrepo/missingrepo-git@latest`, `go mod download vcs-test.golang.org/go/missingrepo/missingrepo-git/notmissing@latest`, which drives the `go` command under the txtar-style harness.

## Control flow
The script drives the scenario in command order: `! go mod download vcs-test.golang.org/go/missingrepo/missingrepo-git@latest`, `go mod download vcs-test.golang.org/go/missingrepo/missingrepo-git/notmissing@latest`. Between and after those commands it validates state with `[!net] skip`, `[!exec:git] skip`, `env GO111MODULE=on`, `env GOPROXY=direct`, `env GOSUMDB=off`, `stderr 'vcs-test.golang.org/go/missingrepo/missingrepo-git: git ls-remote .*: exit status .*'`, so success depends on exact output text, selected modules, or generated file contents.

## Dependencies
Environment preconditions include `GO111MODULE=on`, `GOPROXY=direct`, `GOSUMDB=off`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s checksum database authentication and cache management, module checksum lookup and `go.sum` maintenance, module proxy transport, fallback, and error handling, and 3 more path rather than with a standalone library API.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `! go mod download vcs-test.golang.org/go/missingrepo/missingrepo-git@latest`, `go mod download vcs-test.golang.org/go/missingrepo/missingrepo-git/notmissing@latest`. Pass/fail is refined by `env GO111MODULE=on`, `env GOPROXY=direct`, `env GOSUMDB=off`, `stderr 'vcs-test.golang.org/go/missingrepo/missingrepo-git: git ls-remote .*: exit status .*'`, which verify module listings, diagnostics, rewritten files, or existence checks.
