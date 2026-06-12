# Research: sources/linux/tools/perf/arch/x86/util/tsc.c

## Purpose
This file provides x86 TSC helpers for perf: a direct `rdtsc()` reader and an Intel-only architecture TSC frequency estimator.

## Important APIs/Data Structures
- `rdtsc()` executes the `rdtsc` instruction and combines EDX:EAX into a `u64` timestamp.
- `arch_get_tsc_freq()` returns a cached TSC frequency in Hz when discoverable.
- `cpuinfo_tsc_freq()` falls back to parsing the GHz suffix in `/proc/cpuinfo` model-name lines.

## Control Flow
`arch_get_tsc_freq()` caches its first result. It reads CPUID vendor/largest leaf and returns 0 for non-Intel vendors. If CPUID leaf `0x15` is unavailable or lacks denominator, numerator, or crystal frequency, it falls back to `/proc/cpuinfo`. Otherwise it computes `crystal_hz * ebx / eax`. The fallback scans `/proc/cpuinfo` until a `model name` line with ` @ <GHz>GHz` is found.

## Dependencies
The file uses x86 CPUID helpers from `cpuid.h`, perf debug logging, Linux integer types, standard I/O, math/string/stdlib headers, and the generic TSC declaration header.

## Integration Points
Auxtrace recorders in this slice use `rdtsc()` as a reference timestamp. Generic perf code can call `arch_get_tsc_freq()` through the architecture TSC interface for conversion or display logic.

## Risks
The frequency parser assumes `/proc/cpuinfo` model names contain an ` @ ...GHz` suffix, which is not guaranteed. `arch_get_tsc_freq()` stores the frequency in a static `double` but returns `u64`, which is acceptable for integer values here but should be kept in mind. Non-Intel systems return 0 even if another reliable TSC frequency source exists.

## Test/Build Signals
Build signal is x86 compilation with inline assembly and CPUID helpers. Runtime signals include nonzero frequency on Intel systems with CPUID leaf `0x15` or parseable `/proc/cpuinfo`, and stable `rdtsc()` references used by Intel PT/BTS metadata.
