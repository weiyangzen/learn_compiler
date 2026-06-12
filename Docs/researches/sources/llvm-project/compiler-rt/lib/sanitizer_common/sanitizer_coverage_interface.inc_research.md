# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_coverage_interface.inc

## Purpose
This include file is the sanitizer coverage exported-interface manifest.

## Important APIs/data structures
It lists strong exports such as `__sanitizer_cov_dump`, `__sanitizer_cov_reset`, `__sanitizer_dump_coverage`, and `__sanitizer_dump_trace_pc_guard_coverage`, plus weak coverage callbacks for comparisons, divisions, GEP, indirect calls, load/store tracing, trace-pc-guard initialization, 8-bit counters, bool flags, pc tables, and `__sancov_default_options`.

## Control flow
There is no runtime control flow. Including code defines `INTERFACE_FUNCTION` and `INTERFACE_WEAK_FUNCTION` to generate platform-specific export or thunk metadata.

## Dependencies
The file depends only on the interface macros supplied by its includer. Runtime behavior is implemented in coverage source files and user overrides.

## Integration points
Coverage runtimes and Windows thunk support include this manifest so compiler-generated sanitizer coverage callbacks have consistent symbol handling.

## Risks
Coverage instrumentation is ABI-driven: a missing weak callback can cause link failures for instrumented code, while wrong strong/weak classification can prevent user overrides.

## Test/build signals
Signals include sanitizer coverage link tests for each instrumentation mode, exported symbol checks, and tests where applications override weak callbacks.
