# Research: sources/linux/lib/ubsan.h

## Purpose
This private header defines the ABI structures and handler prototypes used by compiler-generated UBSAN instrumentation in the kernel.

## Important APIs/Data Structures
It declares `enum ubsan_checks`, `struct type_descriptor`, `struct source_location`, and per-check payloads such as `overflow_data`, `implicit_conversion_data`, `type_mismatch_data`, `type_mismatch_data_v1`, `out_of_bounds_data`, `shift_out_of_bounds_data`, `unreachable_data`, `invalid_value_data`, and `alignment_assumption_data`. It also defines `s_max`/`u_max` for maximum integer decoding and `ubsan_linkage` for calling-convention fixes.

## Control Flow
The header has no runtime control flow. It selects 128-bit or 64-bit maximum integer typedefs based on `CONFIG_ARCH_SUPPORTS_INT128`, and on older Clang i386 builds forces `asmlinkage` for UBSAN handlers to work around register-argument issues.

## Dependencies
The declarations depend on kernel integer types, architecture/compiler config macros, and Clang's UBSAN handler ABI.

## Integration Points
`ubsan.c` includes this header to implement handlers. Compiler-generated instrumentation in other objects calls the declared `__ubsan_handle_*()` functions with data matching these structures.

## Risks
Any mismatch with Clang's emitted ABI can corrupt handler interpretation of locations, type metadata, or values. The `source_location.reported` union overlays line/column with a reported bit and must remain consistent with `ubsan.c`.

## Test/Build Signals
Build success for UBSAN-instrumented kernels is the main signal. Runtime correctness is visible through handlers decoding source locations and type/value metadata accurately.
