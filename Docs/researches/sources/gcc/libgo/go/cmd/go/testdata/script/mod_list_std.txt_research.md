# Research: sources/gcc/libgo/go/cmd/go/testdata/script/mod_list_std.txt

## Purpose
This script is a `cmd/go` regression fixture for `mod_list_std`. It uses the script test harness to validate `go list` package and module reporting, module proxy transport, fallback, and error handling, vendor-mode package pattern resolution, and 2 more; the lead scenario is: Outside of GOROOT, our vendored packages should be reported as part of the standard library.

## Important APIs/data structures
The primary script-test API surface is `go list -f '{{if .Standard}}{{.ImportPath}}{{end}}' std cmd`, `go list -deps vendor/golang.org/x/crypto/chacha20`, `go list cmd/...`, `go list $GOROOT/src/...`, `go list std`, `go list all`, and 5 more, which drives the `go` command under the txtar-style harness.

## Control flow
The script drives the scenario in command order: `go list -f '{{if .Standard}}{{.ImportPath}}{{end}}' std cmd`, `go list -deps vendor/golang.org/x/crypto/chacha20`, `go list cmd/...`, `go list $GOROOT/src/...`, `go list std`, `go list -deps vendor/golang.org/x/crypto/chacha20`, `go list all`, `go list -deps -f '{{if not .Standard}}{{.ImportPath}}{{end}}' std`, and 5 more. Between and after those commands it validates state with `env GO111MODULE=on`, `env GOPROXY=off`, `[!gc] skip`, `[short] skip`, `stdout ^vendor/golang\.org/x/net/http2/hpack`, `stdout ^cmd/vendor/golang\.org/x/arch/x86/x86asm`, `! stdout ^golang\.org/x/`, `stdout ^vendor/golang\.org/x/crypto/internal/subtle`, `stdout ^cmd/compile`, `! stdout ^cmd/vendor/golang\.org/x/arch/x86/x86asm`, and 25 more, so success depends on exact output text, selected modules, or generated file contents.

## Dependencies
Environment preconditions include `GO111MODULE=on`, `GOPROXY=off`. Harness-side dependencies include `stdout` assertions.

## Integration points
The script integrates with `cmd/go`'s `go list` package and module reporting, module proxy transport, fallback, and error handling, vendor-mode package pattern resolution, and 2 more path rather than with a standalone library API. `go list` assertions tie the fixture into package loading, module graph exposure, and user-facing formatting.

## Risks
The checks are text-oriented, so small wording changes in diagnostics or listing output can break the fixture even when underlying behavior is still correct. Regular-expression assertions can hide nearby output differences if the expression is too broad, or become brittle if the output format evolves.

## Test/build signals
Primary build/test signals come from `go list -f '{{if .Standard}}{{.ImportPath}}{{end}}' std cmd`, `go list -deps vendor/golang.org/x/crypto/chacha20`, `go list cmd/...`, `go list $GOROOT/src/...`, `go list std`, `go list -deps vendor/golang.org/x/crypto/chacha20`, `go list all`, `go list -deps -f '{{if not .Standard}}{{.ImportPath}}{{end}}' std`, and 5 more. Pass/fail is refined by `env GO111MODULE=on`, `env GOPROXY=off`, `stdout ^vendor/golang\.org/x/net/http2/hpack`, `stdout ^cmd/vendor/golang\.org/x/arch/x86/x86asm`, `! stdout ^golang\.org/x/`, `stdout ^vendor/golang\.org/x/crypto/internal/subtle`, `stdout ^cmd/compile`, `! stdout ^cmd/vendor/golang\.org/x/arch/x86/x86asm`, `stdout ^bytes$`, `! stdout ^builtin$`, and 23 more, which verify module listings, diagnostics, rewritten files, or existence checks.
