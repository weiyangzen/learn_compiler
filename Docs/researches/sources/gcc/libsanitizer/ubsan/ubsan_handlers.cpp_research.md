# Research: sources/gcc/libsanitizer/ubsan/ubsan_handlers.cpp

## Purpose
Implements the main family of C and language-agnostic UBSan runtime handlers for type mismatch, alignment, overflows, bounds checks, invalid values, nullability, pointer overflow, and related checks.

## Important APIs/Data Structures
- Key types: `TypeCheckKind`.
- Key APIs/symbols: `ignoreReport`, `handleTypeMismatchImpl`, `Diag`, `__ubsan_handle_type_mismatch_v1`, `__ubsan_handle_type_mismatch_v1_abort`, `handleAlignmentAssumptionImpl`, `__ubsan_handle_alignment_assumption`, `__ubsan_handle_alignment_assumption_abort`, `handleIntegerOverflowImpl`, `handler_name`, `handleNegateOverflowImpl`, `__ubsan_handle_negate_overflow`, and 59 more.
- Key macros/constants: `UBSAN_OVERFLOW_HANDLER`.

## Control Flow
Each exported `__ubsan_handle_*` entry collects caller context, optionally suppresses or deduplicates the report, and then emits a diagnostic tailored to the check kind. The file mixes shared helper routines with macro-generated wrappers for arithmetic overflow families to keep the ABI surface large but maintainable.

## Dependencies
Visible source dependencies: `"ubsan_platform.h"`, `"ubsan_handlers.h"`, `"ubsan_diag.h"`, `"ubsan_flags.h"`, `"ubsan_monitor.h"`, `"ubsan_value.h"`, `"sanitizer_common/sanitizer_common.h"`. Important compile/runtime gates: `CAN_SANITIZE_UB`, `UBSAN_OVERFLOW_HANDLER`, `SANITIZER_WEAK_ATTRIBUTE`.

## Integration Points
Compiler-generated instrumentation calls directly into these symbols, so this file is the critical execution boundary between instrumented user code and the reporting subsystem. It depends heavily on `ubsan_diag`, `ubsan_monitor`, `ubsan_flags`, and the value/type decoding helpers.

## Risks
Because the handler ABI is compiler-facing, mistakes here become compatibility bugs with existing binaries. The suppression and recoverable-vs-abort distinctions are also subtle: getting them wrong changes whether programs continue, die, or silently ignore important undefined behavior.

## Test/Build Signals
Signals include successful linkage of all exported handler names and runtime test suites for each sanitizer check family. The macro-generated overflow handlers are particularly useful to verify because many distinct symbols share one code path.
