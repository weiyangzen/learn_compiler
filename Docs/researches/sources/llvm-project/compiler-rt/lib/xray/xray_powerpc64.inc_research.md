# Research: sources/llvm-project/compiler-rt/lib/xray/xray_powerpc64.inc

## Purpose

`xray_powerpc64.inc` provides PowerPC64 timestamp-counter support for XRay timing code.

## Important APIs and Data Structures

It defines `readTSC(uint8_t &CPU)`, `getTSCFrequency()`, and `probeRequiredCPUFeatures()`. Linux uses `<sys/platform/ppc.h>`. FreeBSD supplies `__ppc_get_timebase` via the builtin and implements `__ppc_get_timebase_freq()` with `sysctlbyname()`.

## Control Flow

`readTSC()` sets CPU to zero and returns the PowerPC timebase. `getTSCFrequency()` serializes access with a static mutex and returns the platform timebase frequency. Feature probing always returns true.

## Dependencies

It depends on platform PowerPC timebase APIs, `<mutex>`, `<cstdint>`, FreeBSD sysctl headers when applicable, and `xray_defs.h`.

## Integration Points

The timestamp functions are consumed by XRay logging/profiling code through architecture-specific TSC utilities. FDR headers and profiling output include the frequency reported here.

## Risks

CPU id is always zero, so CPU migration is not represented for PowerPC64. Frequency retrieval depends on platform APIs and can serialize through a mutex. Feature probing does not validate hardware capabilities beyond assuming the timebase exists.

## Test and Build Signals

Signals include Linux and FreeBSD PowerPC64 builds, plausible nonzero timebase frequencies, monotonic `readTSC()` behavior, and FDR/profiling logs with usable cycle-frequency metadata.
