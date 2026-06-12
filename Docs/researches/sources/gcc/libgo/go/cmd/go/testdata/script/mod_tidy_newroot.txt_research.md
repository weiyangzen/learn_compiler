# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_tidy_newroot.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_tidy_newroot`. It uses the script test harness to validate module graph cleanup and requirement pruning, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 2 more; the lead scenario is: https://golang.org/issue/45952: 'go mod tidy' in an eager module failed due to an erroneous check on root completeness. Per the issue report: > It may have to do with: > > package A imports package B in go.mod, which imports package C in its own go.mod > package A drops direct dependency on package B … We infer from that that package C is still needed by some other indirect dependency, and must be at a higher version than what is required by that dependency (or else no new root would be needed). An additional package D in its own module satisfies that condition, reproducing the bug.

## Important APIs/data structures
The primary script-test API surface is `go mod tidy`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go`, `require`, `replace` directives. Key inline data structures and fixtures are `go.mod` declares module `example.net/a` with `go`, `require`, `replace` directives, `go.mod.tidy` carries supporting fixture text beginning with `module example.net/a`, `a.go` defines package `a` and imports `example.net/d`, `b/go.mod` declares module `example.net/b` with `go`, `require` directives, and 5 more. Named entities under test include module `example.net/a`, module `example.net/b`, module `example.net/c`, module `example.net/d`, import `example.net/d`, import `example.net/c`, package `a`, package `b`, and 2 more.

## Control flow
The script drives the scenario in command order: `go mod tidy`. Between and after those commands it validates state with `cmp go.mod go.mod.tidy`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `go.mod.tidy`, `a.go`, `b/go.mod`, `b/b.go`, `c/go.mod`, and 3 more, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
The scenario depends on inline fixture files `go.mod`, `go.mod.tidy`, `a.go`, `b/go.mod`, `b/b.go`, `c/go.mod`, `c/c.go`, `d/go.mod`, and 1 more. Harness-side dependencies include `cmp` assertions.

## Integration points
The script integrates with `cmd/go`'s module graph cleanup and requirement pruning, `replace` directive rewriting and local module substitution, missing-import resolution and package-to-module selection, and 2 more path rather than with a standalone library API. Inline modules `example.net/a`, `example.net/b`, `example.net/c`, `example.net/d` act as the upstream and downstream graph nodes that `cmd/go` resolves. Package-level integration is driven by imports such as `example.net/d`, `example.net/c`, which force the loader to cross module boundaries or query versions. `go mod tidy` steps connect it to graph-pruning, missing-import synthesis, and `go.mod`/`go.sum` rewrite logic.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior.

## Test/build signals
Primary build/test signals come from `go mod tidy`. Pass/fail is refined by `cmp go.mod go.mod.tidy`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
