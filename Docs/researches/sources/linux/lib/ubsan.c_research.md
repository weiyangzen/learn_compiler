# Research: sources/linux/lib/ubsan.c

## Purpose
This file implements the kernel Undefined Behavior Sanitizer reporting runtime for non-trap builds and failure-string mapping for trap/KVM EL2 builds.

## Important APIs/Data Structures
The exported handler entry points include `__ubsan_handle_add_overflow()`, `__ubsan_handle_sub_overflow()`, `__ubsan_handle_mul_overflow()`, `__ubsan_handle_negate_overflow()`, `__ubsan_handle_implicit_conversion()`, `__ubsan_handle_divrem_overflow()`, `__ubsan_handle_type_mismatch()`, `__ubsan_handle_type_mismatch_v1()`, `__ubsan_handle_out_of_bounds()`, `__ubsan_handle_shift_out_of_bounds()`, `__ubsan_handle_builtin_unreachable()`, `__ubsan_handle_load_invalid_value()`, and `__ubsan_handle_alignment_assumption()`. Helpers decode `struct type_descriptor`, source locations, signed/unsigned values, and duplicate-report state.

## Control Flow
When trap reporting is configured, `report_ubsan_failure()` maps Clang sanitizer handler enum values to kernel warning strings for enabled checks. In non-trap builds, handlers first call `suppress_report()` to avoid recursion and duplicate source-location reports, then print a prologue, format type/value-specific diagnostics, dump the stack in the epilogue, notify KUnit of current-test failure, and honor panic-on-warn behavior. Type-mismatch and shift handlers save/restore user access state around diagnostic work.

## Dependencies
The file depends on kernel logging, bit operations, scheduler current task state, user access save/restore, KUnit test-bug integration, config flags for UBSAN subfeatures, and the ABI structures declared in `ubsan.h`.

## Integration Points
Compiler-inserted UBSAN runtime calls enter these handlers. KUnit integrates via `kunit_fail_current_test()`, so sanitizer reports during tests become test failures.

## Risks
The handler ABI must match Clang's emitted data structures and calling convention. Recursion suppression and reported-bit packing are architecture/endian-sensitive. `__ubsan_handle_builtin_unreachable()` panics after reporting because returning would violate the compiler contract.

## Test/Build Signals
Build success confirms enabled UBSAN features match available handlers. Runtime signals are formatted `UBSAN:` reports, single-report suppression per source location, KUnit failures for in-test reports, and exported symbols available to instrumented objects.
