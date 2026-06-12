# Research: sources/llvm-project/compiler-rt/include/sanitizer/coverage_interface.h

## Purpose

This header exposes the public sanitizer coverage control interface. It gives instrumented programs and test harnesses a small C ABI for dumping, resetting, and explicitly writing coverage program-counter data collected by sanitizer coverage instrumentation.

## Important APIs/Data Structures

- `__sanitizer_cov_dump()` records and dumps the current coverage information.
- `__sanitizer_cov_reset()` clears collected coverage information.
- `__sanitizer_dump_coverage(const uintptr_t *pcs, uintptr_t len)` dumps an explicit array of program counters and sorts them by module into `.sancov` files.
- The header does not define new data structures. Its only data-bearing API is the `pcs` array plus `len` argument to `__sanitizer_dump_coverage`.

## Control Flow

The header provides declarations only. The expected caller flow is simple:

1. Program execution collects sanitizer coverage through compiler/runtime instrumentation.
2. A caller invokes `__sanitizer_cov_dump` to flush accumulated coverage, or `__sanitizer_dump_coverage` to dump a supplied PC array.
3. A caller invokes `__sanitizer_cov_reset` when it wants subsequent coverage collection to start from an empty state.

The file itself performs no dispatch and has no conditional runtime behavior beyond C++ linkage wrapping.

## Dependencies

The header includes `<sanitizer/common_interface_defs.h>` for `SANITIZER_CDECL` and shared sanitizer ABI conventions. It uses `uintptr_t` through that dependency's `<stdint.h>` include. It is C-compatible and wraps the declarations in `extern "C"` for C++.

## Integration Points

This interface is consumed by programs built with sanitizer coverage instrumentation, fuzzing tools, and test runners that need explicit coverage lifecycle control. It integrates with common sanitizer reporting and sandbox behavior indirectly through `common_interface_defs.h`, especially because sandbox coverage settings are declared in the common header.

## Risks

- The include guard is spelled `SANITIZER_COVERAG_INTERFACE_H`, missing the second `E` in `COVERAGE`. That spelling is part of the current header contract; changing it casually could affect code that observes or reuses the macro.
- Dumping explicit PCs requires a valid `pcs` pointer and accurate `len`; mismatches can lead runtime implementations to read invalid memory.
- Resetting coverage at the wrong point can discard data expected by fuzzers or coverage tests.
- The `.sancov` output behavior depends on runtime implementation and module attribution, not on logic in this header.

## Test/Build Signals

- C and C++ include tests should verify the header compiles through `<sanitizer/coverage_interface.h>`.
- Link tests need a sanitizer runtime that provides the three declared symbols.
- Functional tests should check that `__sanitizer_cov_dump` produces coverage output, `__sanitizer_cov_reset` clears state, and `__sanitizer_dump_coverage` writes module-sorted `.sancov` files for explicit PC arrays.
- Header-only checks should preserve the current guard spelling unless the broader include ecosystem is migrated deliberately.
