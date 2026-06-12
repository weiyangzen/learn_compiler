# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_run_pkgerror.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_run_pkgerror`. It uses the script test harness to validate `go list` package and module reporting, module-aware test loading and caching, module-aware `go run` package selection, and 1 more; the lead scenario is: https://golang.org/issue/39986: files reported as invalid by go/build should be listed in InvalidGoFiles.

## Important APIs/data structures
The primary script-test API surface is `go list -e -f '{{.Incomplete}}{{"\n"}}{{.Error}}{{"\n"}}{{.InvalidGoFiles}}{{"\n"}}' .`, `! go build`, `! go list .`, `! go run .`, `! go run ./...`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `go.mod` declares module `m` with `go` directives, `m.go` defines package `m`, `main.go` defines package `main`. Named entities under test include module `m`, package `m`, package `main`.

## Control flow
The script drives the scenario in command order: `go list -e -f '{{.Incomplete}}{{"\n"}}{{.Error}}{{"\n"}}{{.InvalidGoFiles}}{{"\n"}}' .`, `! go build`, `! go list .`, `! go run .`, `! go run ./...`. Between and after those commands it validates state with `stdout '^true\nfound packages m \(m\.go\) and main \(main\.go\) in '$PWD'\n\[main.go\]\n'`, `stderr '^found packages m \(m\.go\) and main \(main\.go\) in '$PWD'$'`, `stderr '^found packages m \(m\.go\) and main \(main\.go\) in '$PWD'$'`, `! stderr 'no packages loaded'`, `stderr '^found packages m \(m\.go\) and main \(main\.go\) in '$PWD'$'`, `! stderr 'no packages loaded'`, `stderr '^found packages m \(m\.go\) and main \(main\.go\) in '$PWD'$'`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `m.go`, `main.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `m.go`, `main.go`. Harness-side dependencies include `stdout` assertions, `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, module-aware test loading and caching, module-aware `go run` package selection, and 1 more path rather than with a standalone library API. Inline modules `m` act as the upstream and downstream graph nodes that `cmd/go` resolves. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting. Executable package selection is part of the integration surface because the script asks `cmd/go` to resolve runnable packages by path and version.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior.

## Test/build signals
Primary build/test signals come from `go list -e -f '{{.Incomplete}}{{"\n"}}{{.Error}}{{"\n"}}{{.InvalidGoFiles}}{{"\n"}}' .`, `! go build`, `! go list .`, `! go run .`, `! go run ./...`. Pass/fail is refined by `stdout '^true\nfound packages m \(m\.go\) and main \(main\.go\) in '$PWD'\n\[main.go\]\n'`, `stderr '^found packages m \(m\.go\) and main \(main\.go\) in '$PWD'$'`, `stderr '^found packages m \(m\.go\) and main \(main\.go\) in '$PWD'$'`, `! stderr 'no packages loaded'`, `stderr '^found packages m \(m\.go\) and main \(main\.go\) in '$PWD'$'`, `! stderr 'no packages loaded'`, `stderr '^found packages m \(m\.go\) and main \(main\.go\) in '$PWD'$'`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
