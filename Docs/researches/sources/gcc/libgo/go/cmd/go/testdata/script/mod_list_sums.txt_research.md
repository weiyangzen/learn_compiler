# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_list_sums.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_list_sums`. It uses the script test harness to validate `go list` package and module reporting, module checksum lookup and `go.sum` maintenance, `go mod init` path inference and bootstrap behavior, and 3 more; the lead scenario is: https://golang.org/issue/41297: 'go list -m' should not require go.sum with -versions or when all args are version queries.

## Important APIs/data structures
The primary script-test API surface is `go mod init m`, `go mod edit -require=rsc.io/quote@v1.5.1`, `go list -m -mod=readonly rsc.io/quote@latest`, `go list -m -mod=readonly -versions rsc.io/quote`, `! go list -m -mod=readonly rsc.io/quote@<v1.5.2`, `! go list -m -mod=readonly -versions rsc.io/sampler`, which drives the `go` command under the txtar-style harness.

## Control flow
The script drives the scenario in command order: `go mod init m`, `go mod edit -require=rsc.io/quote@v1.5.1`, `go list -m -mod=readonly rsc.io/quote@latest`, `go list -m -mod=readonly -versions rsc.io/quote`, `! go list -m -mod=readonly rsc.io/quote@<v1.5.2`, `! go list -m -mod=readonly -versions rsc.io/sampler`. Between and after those commands it validates state with `stdout '^rsc\.io/quote v1\.5\.2$'`, `! stderr .`, `stdout 'rsc\.io/quote v1\.0\.0 .* v1\.5\.3-pre1$'`, `! stderr .`, `stderr '^go: updates to go.sum needed, disabled by -mod=readonly$'`, `! stderr 'missing go.sum entry'`, `stderr '^go: rsc\.io/quote@v1\.5\.1: missing go\.sum entry; to add it:\n\tgo mod download rsc\.io/quote$'`, so success depends on exact output text, selected modules, or generated file contents.

## Dependencies
Harness-side dependencies include `stdout` assertions, `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, module checksum lookup and `go.sum` maintenance, `go mod init` path inference and bootstrap behavior, and 3 more path rather than with a standalone library API. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior.

## Test/build signals
Primary build/test signals come from `go mod init m`, `go mod edit -require=rsc.io/quote@v1.5.1`, `go list -m -mod=readonly rsc.io/quote@latest`, `go list -m -mod=readonly -versions rsc.io/quote`, `! go list -m -mod=readonly rsc.io/quote@<v1.5.2`, `! go list -m -mod=readonly -versions rsc.io/sampler`. Pass/fail is refined by `stdout '^rsc\.io/quote v1\.5\.2$'`, `! stderr .`, `stdout 'rsc\.io/quote v1\.0\.0 .* v1\.5\.3-pre1$'`, `! stderr .`, `stderr '^go: updates to go.sum needed, disabled by -mod=readonly$'`, `! stderr 'missing go.sum entry'`, `stderr '^go: rsc\.io/quote@v1\.5\.1: missing go\.sum entry; to add it:\n\tgo mod download rsc\.io/quote$'`, which verify module listings, diagnostics, rewritten files, or existence checks.
