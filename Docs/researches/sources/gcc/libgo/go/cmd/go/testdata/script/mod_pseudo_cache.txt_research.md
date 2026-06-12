# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_pseudo_cache.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_pseudo_cache`. It uses the script test harness to validate checksum database authentication and cache management, module checksum lookup and `go.sum` maintenance, module proxy transport, fallback, and error handling, and 2 more; the lead scenario is: Regression test for golang.org/issue/27171: after resolving an older pseudo-version of a commit, future resolution of that commit by hash should choose the highest appropriate pseudo-version instead of the cached one.

## Important APIs/data structures
The primary script-test API surface is `go mod download -json golang.org/x/text@v0.0.0-20171215141712-a1b916ed6726`, `go mod download -json golang.org/x/text@a1b916ed6726`, which drives the `go` command under the txtar-style harness.

## Control flow
The script drives the scenario in command order: `go mod download -json golang.org/x/text@v0.0.0-20171215141712-a1b916ed6726`, `go mod download -json golang.org/x/text@a1b916ed6726`, `go mod download -json golang.org/x/text@a1b916ed6726`, `go mod download -json golang.org/x/text@a1b916ed6726`. Between and after those commands it validates state with `[!net] skip`, `[!exec:git] skip`, `env GO111MODULE=on`, `env GOPROXY=direct`, `env GOSUMDB=off`, `stdout '"Version": "v0.0.0-20171215141712-a1b916ed6726",'`, `env GOPROXY=off`, `stdout '"Version": "v0.0.0-20171215141712-a1b916ed6726",'`, `env GOPROXY=direct`, `stdout '"Version": "v0.3.1-0.20171215141712-a1b916ed6726",'`, and 2 more, so success depends on exact output text, selected modules, or generated file contents.

## Dependencies
Environment preconditions include `GO111MODULE=on`, `GOPROXY=direct`, `GOSUMDB=off`, `GOPROXY=off`. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s checksum database authentication and cache management, module checksum lookup and `go.sum` maintenance, module proxy transport, fallback, and error handling, and 2 more path rather than with a standalone library API.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go mod download -json golang.org/x/text@v0.0.0-20171215141712-a1b916ed6726`, `go mod download -json golang.org/x/text@a1b916ed6726`, `go mod download -json golang.org/x/text@a1b916ed6726`, `go mod download -json golang.org/x/text@a1b916ed6726`. Pass/fail is refined by `env GO111MODULE=on`, `env GOPROXY=direct`, `env GOSUMDB=off`, `stdout '"Version": "v0.0.0-20171215141712-a1b916ed6726",'`, `env GOPROXY=off`, `stdout '"Version": "v0.0.0-20171215141712-a1b916ed6726",'`, `env GOPROXY=direct`, `stdout '"Version": "v0.3.1-0.20171215141712-a1b916ed6726",'`, `env GOPROXY=off`, `stdout '"Version": "v0.3.1-0.20171215141712-a1b916ed6726",'`, which verify module listings, diagnostics, rewritten files, or existence checks.
