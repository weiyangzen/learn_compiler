# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_proxy_https.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_proxy_https`. It uses the script test harness to validate `go list` package and module reporting, checksum database authentication and cache management, module checksum lookup and `go.sum` maintenance, and 2 more; the lead scenario is: GOPROXY file paths must provide the "file://" prefix explicitly.

## Important APIs/data structures
The primary script-test API surface is `! go list -versions -m golang.org/x/text`, `go list -versions -m golang.org/x/text`, which drives the `go` command under the txtar-style harness. Embedded `go.mod` files exercise `module`, `go` directives. Key inline data structures and fixtures are `go.mod` declares module `example.com` with `go` directives, `$WORK/proxydir/README.md` carries supporting fixture text beginning with `This proxy contains no data.`. Named entities under test include module `example.com`.

## Control flow
The script drives the scenario in command order: `! go list -versions -m golang.org/x/text`, `go list -versions -m golang.org/x/text`. Between and after those commands it validates state with `env GO111MODULE=on`, `env GOPROXY=$WORK/proxydir`, `stderr 'invalid proxy URL.*proxydir'`, `[!net] stop`, `env GOPROXY=proxy.golang.org`, `env GOSUMDB=`, so success depends on exact output text, selected modules, or generated file contents. Control then fans into inline fixtures loaded from `go.mod`, `$WORK/proxydir/README.md`, which establish the module roots, imported packages, or expected comparison files consumed by the commands above.

## Dependencies
Environment preconditions include `GO111MODULE=on`, `GOPROXY=$WORK/proxydir`, `GOPROXY=proxy.golang.org`, `GOSUMDB=`. The scenario depends on inline fixture files `go.mod`, `$WORK/proxydir/README.md`. Harness-side dependencies include `stderr` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, checksum database authentication and cache management, module checksum lookup and `go.sum` maintenance, and 2 more path rather than with a standalone library API. Inline modules `example.com` act as the upstream and downstream graph nodes that `cmd/go` resolves. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Inline `go.mod` files encode semantic edge cases compactly; subtle changes in direct/indirect marking, pruning, or replacement order can flip the expected result. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves. Network-facing scenarios are sensitive to fallback order, cache state, and security policy, so a small resolver change can cascade into different fetch behavior.

## Test/build signals
Primary build/test signals come from `! go list -versions -m golang.org/x/text`, `go list -versions -m golang.org/x/text`. Pass/fail is refined by `env GO111MODULE=on`, `env GOPROXY=$WORK/proxydir`, `stderr 'invalid proxy URL.*proxydir'`, `env GOPROXY=proxy.golang.org`, `env GOSUMDB=`, which verify module listings, diagnostics, rewritten files, or existence checks. Embedded `go.mod` fixtures provide an additional signal because successful runs either preserve them exactly or rewrite them in the asserted way.
