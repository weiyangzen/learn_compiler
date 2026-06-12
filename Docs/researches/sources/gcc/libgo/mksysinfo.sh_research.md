# Research: sources/gcc/libgo/mksysinfo.sh

## Purpose
This script generates the `syscall` package’s `tmp-sysinfo.go` from raw system-header dumps. It converts low-level `_FOO` declarations into exported Go constants, structures, and fallback values that the higher-level standard library expects to exist on each port.

## Important APIs/Data Structures
Its inputs are `gen-sysinfo.go` and `errno.i`, and its outputs include errno constants, `Flock_t`, signal numbers, syscall numbers, socket constants, epoll constants, ptrace constants, struct sizes, and translated type names like `Timeval`, `Timespec`, `Sysctlnode`, and `InotifyEvent`.

## Control Flow
The script writes a package preamble, filters out declarations that require manual handling, rewrites type names through large `sed` passes, appends errno constants, materializes numerous constant families by grepping `_PREFIX_` patterns, fills platform gaps with explicit defaults, and finally adds size constants and `uint128` when required by later packages like `net` or platform-specific ABI definitions.

## Dependencies
It depends on the shape of `gen-sysinfo.go`, standard shell text tools, and OS-specific helpers like `oslevel` in AIX branches. The comments make clear it is compensating for gaps and oddities in both glibc and non-glibc environments.

## Integration Points
The file is a central generator in the syscall porting pipeline. The resulting Go source is consumed by packages such as `syscall`, `os`, `internal/poll`, `net`, and tracing/debug code that expect a broad, uniform constant surface.

## Risks
This script encodes a large amount of platform policy in pattern matches and defaults, so regressions can hide until a specific package or architecture fails. It also intentionally exports some over-broad matches and carries many historical compatibility hacks, making long-term maintenance difficult.

## Test/Build Signals
The practical signal is generated output or a successful build step that consumes this script without mismatches.
