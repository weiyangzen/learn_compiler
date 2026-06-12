# Research: sources/gcc/libgo/go/golang.org/x/sys/cpu/cpu_gccgo_x86.c

## Purpose
This C bridge exposes x86 CPU feature probes needed by the `golang.org/x/sys/cpu` package when built with gccgo. It wraps compiler intrinsics and inline assembly in exported functions that Go code can call.

## Important APIs/Data Structures
The two key functions are `gccgoGetCpuidCount`, which wraps `__get_cpuid_count`, and `gccgoXgetbv`, which executes `xgetbv` for XCR 0. The primary data types are `uint32_t` leaf/register values passed by pointer so Go can receive raw CPU feature registers.

## Control Flow
`gccgoGetCpuidCount` delegates directly to the GCC intrinsic and returns its success flag. `gccgoXgetbv` zeroes `ecx` and executes inline assembly to read the extended control register into `eax` and `edx`.

## Dependencies
The file depends on `<cpuid.h>`, `<stdint.h>`, x86-family build tags (`386 amd64 amd64p32`), and gccgo. It also depends on processor support and compilation on an architecture where `xgetbv` is valid.

## Integration Points
Go code in `x/sys/cpu` uses these functions during startup or feature detection to discover CPUID leaves and OS-enabled extended state. This bridge exists because some required intrinsics are `static` or unavailable directly from Go in gccgo mode.

## Risks
Executing `xgetbv` on unsupported hardware or without proper guarding can fault, so higher-level code must check CPUID feature bits first. Inline assembly and architecture constraints also make the file non-portable outside the intended x86 gccgo targets.

## Test/Build Signals
The build tags at the top are explicit build signals limiting the file to x86 gccgo configurations. The comment explaining why `__get_cpuid_count` must be wrapped and why `_xgetbv` is avoided documents the practical compatibility constraints behind the bridge.
