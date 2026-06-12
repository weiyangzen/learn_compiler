# Research: sources/gcc/libgo/go/cmd/go/mkalldocs.sh

## Purpose
This shell script regenerates `alldocs.go` for `cmd/go`. Its job is to build the current `go` command, run its built-in documentation generator, format the resulting Go source, and remove the temporary binary.

## Important APIs/Data Structures
The script is intentionally minimal and uses a straight-line Bash pipeline: `set -e`, `go build -o go.latest`, `GO111MODULE='' ./go.latest help documentation >alldocs.go`, `gofmt -w alldocs.go`, `rm go.latest`. The important artifacts are the temporary executable `go.latest` and the generated source file `alldocs.go`. The in-file comment also records a contract with `TestDocsUpToDate` in `help_test.go`: if the documentation-generation command changes, that test must change too.

## Control Flow
Execution is linear and fail-fast because of `set -e`. The script builds `go.latest`, invokes `GO111MODULE='' ./go.latest help documentation` to dump documentation into `alldocs.go`, runs `gofmt -w` on that output, and finally deletes the temporary binary. There is no branching or cleanup trap; any failing command aborts the script immediately.

## Dependencies
The script depends on Bash, a working Go toolchain capable of building `cmd/go`, and the documentation subcommand exposed by the built binary. It also depends on `gofmt` being available in the toolchain and on the current working directory being the `cmd/go` source tree so relative paths resolve correctly.

## Integration Points
`alldocs.go` is the integration artifact. Once regenerated, it becomes part of the `cmd/go` source tree and is compared by tests such as `TestDocsUpToDate`. The script therefore bridges the live help output of the tool and the checked-in generated documentation source.

## Risks
This script is brittle by design: command spelling, environment setup, output location, and temporary binary naming all need to stay aligned with the surrounding tests. Clearing `GO111MODULE` prevents module-mode surprises, but it also encodes an environment assumption that can become stale if the build process changes.

## Test/Build Signals
The script exposes a clear success chain: `go build` must succeed, `help documentation` must emit valid Go code, `gofmt` must accept the output, and `go.latest` must be removable afterward. The embedded comment about `TestDocsUpToDate` is the main regression signal linking this script to automated verification.
