# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_list_test_cycle.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_list_test_cycle`. It uses the script test harness to validate `go list` package and module reporting, `go mod init` path inference and bootstrap behavior, missing-import resolution and package-to-module selection, and 1 more; the lead scenario is: https://golang.org/issue/45863: a typo in a test package leading to an import cycle should be diagnosed, instead of causing an infinite loop. The failure mode of this test prior to the fix was a timeout or OOM crash.

## Important APIs/data structures
The primary script-test API surface is `go list -e -test -deps ./datastore/sql`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `go.mod` declares module `golang.org/issue45863` with `go` directives, `datastore/datastore_health.go` defines package `datastore` and imports `golang.org/issue45863/datastore`, `golang.org/issue45863/datastore/sql`, `datastore/sql/sql.go` defines package `sql`, `datastore/sql/sql_test.go` defines package `sql` and imports `golang.org/issue45863/datastore`. Named entities under test include module `golang.org/issue45863`, import `golang.org/issue45863/datastore`, package `datastore`, package `sql`.

## Control flow
The script drives the scenario in command order: `go list -e -test -deps ./datastore/sql`. Control then fans into inline fixtures loaded from `go.mod`, `datastore/datastore_health.go`, `datastore/sql/sql.go`, `datastore/sql/sql_test.go`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `datastore/datastore_health.go`, `datastore/sql/sql.go`, `datastore/sql/sql_test.go`.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, `go mod init` path inference and bootstrap behavior, missing-import resolution and package-to-module selection, and 1 more path rather than with a standalone library API. Inline modules `golang.org/issue45863` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `golang.org/issue45863/datastore`, which force the loader to cross module boundaries or query versions. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior.

## Test/build signals
Primary build/test signals come from `go list -e -test -deps ./datastore/sql`. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
