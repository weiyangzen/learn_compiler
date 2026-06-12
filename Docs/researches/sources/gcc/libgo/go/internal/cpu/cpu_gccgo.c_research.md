# Research: sources/gcc/libgo/go/internal/cpu/cpu_gccgo.c

## Purpose
This file is the architecture bridge that lets libgo's `internal/cpu` package query processor features under gccgo. It exposes platform-specific instructions through stable Go-callable C entry points.

## Important APIs/Data Structures
On x86, it exports `cpuid` and `xgetbv` returning small structs with register snapshots. On s390x, it exports `stfle`, `kmQuery`, `kmcQuery`, `kmctrQuery`, `kmaQuery`, `kimdQuery`, `klmdQuery`, and `kdsaQuery`, using `facilityList` and `queryResult` structs. On AArch64, it exports `getisar0` and `getMIDR` returning raw system register values.

## Control Flow
Each function is a thin wrapper around one hardware query: x86 delegates to `__get_cpuid_count` or inline `xgetbv`; s390x issues specific instruction opcodes via inline assembly after setting query function code `0`; AArch64 reads system registers with `mrs`. There is almost no branching beyond architecture selection at compile time.

## Dependencies
The file depends on architecture macros, `<stdint.h>`, x86 headers `<cpuid.h>` and `<x86intrin.h>`, and `runtime.h` for Go symbol naming. It also depends on compiler support for inline assembly and on privileged or user-accessible CPU instructions behaving as expected on each target.

## Integration Points
`internal/cpu` uses these wrappers during initialization to populate feature flags that higher-level packages consult for optimized code paths and cryptographic acceleration. The file is therefore a foundational runtime dependency for feature-gated performance decisions.

## Risks
Incorrect register decoding or unsafe instruction execution can mis-detect CPU capabilities or fault on unsupported systems. Architecture-specific inline assembly is also maintenance-heavy, and subtle ABI mistakes in returned structs would corrupt feature probing in ways that are hard to diagnose.

## Test/Build Signals
The exported symbol names map directly into `internal_1cpu.*`, which is the main integration signal. The heavy use of compile-time architecture blocks and query-specific comments shows the file is intended as a cross-platform hardware-probing layer rather than general-purpose C code.
