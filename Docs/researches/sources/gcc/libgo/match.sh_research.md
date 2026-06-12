# Research: sources/gcc/libgo/match.sh

## Purpose
This script implements Go build-constraint selection for libgo in POSIX shell. Given a source directory and target properties, it returns the non-test `.go` files that should be compiled for that target, mirroring the package file-selection logic of the Go toolchain.

## Important APIs/Data Structures
Its interface is a set of flags such as `--srcdir`, `--goarch`, `--goos`, `--extrafiles`, `--tag`, and `--nocgo`. The main internal helper is `gobuild()`, which rewrites a `//go:build` boolean expression into shell arithmetic by substituting target tags with `1` and nonmatching tags with `0`.

## Control Flow
The script parses command-line flags, changes into the source directory, collects non-test `.go` files, and then evaluates each file in two stages. It first screens filename suffix tags like `_linux.go` or `_amd64.go`; if those pass, it prefers explicit `//go:build` lines and otherwise evaluates legacy `// +build` groups, finally echoing the matched file list plus any caller-supplied extras.

## Dependencies
It depends on POSIX shell, `sed`, `grep`, and a stable set of recognized `GOOS`, `GOARCH`, `gccgo`, and experiment tags. It also assumes source files place build directives before the `package` clause, matching Go conventions.

## Integration Points
The comments note parity with `testsuite/gotest`, and the output feeds build recipes that need target-specific Go file sets. This script is effectively a lightweight compatibility layer letting Automake/configure-based builds mimic Go package selection.

## Risks
The boolean-expression rewriting is intentionally narrow and may drift from upstream Go semantics if new constraint syntax or tags appear. Regex-based filename parsing also makes this sensitive to unconventional file names, and shell arithmetic handling of `386` requires a dedicated workaround already visible in the script.

## Test/Build Signals
The practical signal is generated output or a successful build step that consumes this script without mismatches.
