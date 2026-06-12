# Research: sources/gcc/libsanitizer/tsan/tsan_flags.inc

## Purpose
Centralizes the declarative list of TSan runtime flags so multiple translation units can materialize fields, defaults, and parser registrations from one source.

## Important APIs/Data Structures
- Repeated `TSAN_FLAG(Type, Name, DefaultValue, Description)` entries for options such as `enable_annotations`, `report_bugs`, `history_size`, `io_sync`, `suppressions`, `shared_ptr_interceptor`, and Apple-only `lock_during_write`.

## Control Flow
This file is included under different macro definitions. In `tsan_flags.h` it expands into fields of `Flags`; in `tsan_flags.cpp` it expands into default assignments and parser registration calls.

## Dependencies
Depends on the includer defining `TSAN_FLAG` and, for some defaults, on platform macros like `SANITIZER_APPLE`.

## Integration Points
Acts as the single flag schema for the TSan runtime. Any addition or removal here changes both the in-memory `Flags` structure and the recognized runtime options.

## Risks
Because it is macro-driven, mismatched expectations in includers can create subtle compile or semantic errors. Default values here directly shape runtime behavior, so small edits can have wide consequences.

## Test/Build Signals
Signals come from successful expansion in both header and source contexts and from option-parsing tests that validate descriptions, defaults, and environment handling.
