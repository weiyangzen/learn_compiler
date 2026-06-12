# Research: sources/gcc/libgo/go/cmd/go/testdata/script/toolexec.txt

## Purpose
This script test exercises `-toolexec` interception of compiler and linker tool invocations. Build our simple toolexec program. It acts as a regression fixture for `cmd/go`, encoding the command sequence and observable outcomes that should remain stable across future loader, module, workspace, vendor, build, or test-system changes.

## Important APIs/Data Structures
- The dominant command surface is `go build`, `go test`; these are the `cmd/go` entry points whose behavior this script freezes.
- Important state is pushed through environment variables: `GOCACHE`. Those knobs select module mode, workspace state, feature flags, or output locations.
- Key embedded data structures are the inline fixture files `go.mod`, `foo.go`, `foo_test.go`, `foo_separate_test.go`, `withcgo/withcgo.go`, `withcgo/stub.go`, `withasm/withasm.go`, `withasm/withasm_amd64.s`, with additional fixtures extending the scenario.
- Feature guards such as `[short] skip`, `[amd64] stderr -count=2 '^asm'${GOEXE}' TOOLEXEC_IMPORTPATH="test/main/withasm"$'`, `[cgo] stderr -count=2 '^cgo'${GOEXE}' TOOLEXEC_IMPORTPATH="test/main/withcgo"$'`, `[cgo] stderr -count=1 '^compile'${GOEXE}' TOOLEXEC_IMPORTPATH="test/main/withcgo"$'` define when the scenario is expected to run, avoiding false negatives on builders that intentionally lack the required capability.

## Control Flow
1. Build our simple toolexec program.
2. Use an ephemeral build cache so that our toolexec output is not cached for any stale standard-library dependencies. TODO(#27628): This should not be necessary.
3. Build the main package with our toolexec program. For each action, it will print the tool's name and the TOOLEXEC_IMPORTPATH value. We expect to compile each package once, and link the main package once. Don't check the entire output at once, because the order in which the tools are run is irrelevant here. Finally, note that asm and cgo are run twice.
4. The run is closed out with `stderr` checks and `!`-prefixed expected failures, so most of the scenario’s value is in user-visible verification rather than setup alone.

## Dependencies
- The file is consumed by the `cmd/go` script test harness, so every line uses the txtar-like command language (`env`, `cd`, `stdout`, `stderr`, `cmpenv`, `grep`, `!` for expected failure, and fixture sections introduced by `-- path --`).
- Primary toolchain surface: `go build`, `go test`.
- Scenario gating depends on environment knobs such as `GOCACHE` and skip/feature guards such as `[short] skip`, `[amd64] stderr -count=2 '^asm'${GOEXE}' TOOLEXEC_IMPORTPATH="test/main/withasm"$'`, `[cgo] stderr -count=2 '^cgo'${GOEXE}' TOOLEXEC_IMPORTPATH="test/main/withcgo"$'`, `[cgo] stderr -count=1 '^compile'${GOEXE}' TOOLEXEC_IMPORTPATH="test/main/withcgo"$'`.
- Non-`go` helpers used by the script include `env`, `stderr`, so the test also depends on shell-visible filesystem or process behavior.
- The script embeds 9 fixture file(s): `go.mod`, `foo.go`, `foo_test.go`, `foo_separate_test.go`, `withcgo/withcgo.go`, `withcgo/stub.go`, plus 3 more fixture file(s). That includes 7 Go source file(s), 1 module/workspace file(s), and 1 additional asset or helper file(s).

## Integration Points
- This script anchors the `toolexec.txt` regression in the ``-toolexec` interception of compiler and linker tool invocations` coverage area of `cmd/go`, so it serves as an executable behavioral contract rather than a reusable program module.
- Embedded `go.mod` or `go.work` fixtures integrate directly with module/workspace loading, letting the script observe version selection, replacement, and metadata rewrite behavior.
- Embedded Go sources provide the package graph, tests, fuzz targets, examples, or main packages that trigger the specific loader/build behavior under scrutiny.
- Because the assertions inspect command output and sometimes built binaries or generated files, the scenario integrates package loading with build, execution, or metadata inspection paths.

## Risks
- The scenario is regression-oriented, so the main risk is subtle divergence between the script harness assertions and actual `cmd/go` behavior after loader, resolver, or build-graph changes

## Test/Build Signals
- Execution is gated by `[short] skip`, `[amd64] stderr -count=2 '^asm'${GOEXE}' TOOLEXEC_IMPORTPATH="test/main/withasm"$'`, `[cgo] stderr -count=2 '^cgo'${GOEXE}' TOOLEXEC_IMPORTPATH="test/main/withcgo"$'`, `[cgo] stderr -count=1 '^compile'${GOEXE}' TOOLEXEC_IMPORTPATH="test/main/withcgo"$'`, which documents the builder features required for the assertions to be valid.
- The script issues 3 direct `go` command invocation(s), mixing success paths with expected failures to pin both normal behavior and diagnostics.
- Observed outputs are validated with `stderr`, so the test is sensitive to exact text, regex shape, and file-content mutations.
- Inline fixtures make the script self-contained: 9 embedded file(s) are materialized before execution, so outcomes depend on the declared miniature package/module graph instead of ambient repository state.
