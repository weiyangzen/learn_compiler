# Research: sources/llvm-project/libc/include/llvm-libc-macros/linux/sched-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/linux/sched-macros.h` provides platform-specific macro definitions for scheduler policy and CPU-set helper macros.

## Important APIs and Data Structures

Important macros exported or controlled here include `SCHED_OTHER`, `SCHED_FIFO`, `SCHED_RR`, `SCHED_BATCH`, `SCHED_ISO`, `SCHED_IDLE`, `SCHED_DEADLINE`, `CPU_SETSIZE`, `NCPUBITS`, `CPU_COUNT_S`, `CPU_COUNT`, `CPU_ZERO_S`, `CPU_ZERO`, `CPU_SET_S`, `CPU_SET`, `CPU_ISSET_S`, `CPU_ISSET`.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are none declared. Conditional compilation keys visible in the file include none declared.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
