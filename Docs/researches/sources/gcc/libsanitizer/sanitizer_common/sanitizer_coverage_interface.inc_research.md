# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_coverage_interface.inc

## Purpose
This include is the symbol inventory for the SanitizerCoverage public interface. It keeps all coverage hooks in one macro-driven list so import/export declarations stay synchronized.

## Important APIs/Data Structures
The list includes dump/reset entry points, trace-pc-guard hooks, comparison/division/GEP callbacks, 8-bit counter and bool-flag initializers, pc-table initialization, and the weak `__sancov_default_options` hook.

## Control Flow
There is no runtime logic in this file. The includer maps `INTERFACE_FUNCTION` and `INTERFACE_WEAK_FUNCTION` to declarations, exports, or weak registrations.

## Dependencies
The only direct dependency is the macro contract supplied by the including translation unit. The actual callback implementations are defined in coverage runtime sources such as the libc-dependent or Fuchsia controllers.

## Integration Points
Windows runtime thunks, sanitizer interface headers, and any export generation mechanism include this list to derive the coverage API surface from one source of truth.

## Risks
As with the common interface lists, the main risk is skew between this manifest and the concrete runtime symbols. Weak callbacks make that skew harder to notice because missing definitions can degrade functionality without causing a link failure.

## Test/Build Signals
This file is compile-time metadata. Correct expansion into runtime thunks or interface declarations is the only meaningful build signal.
