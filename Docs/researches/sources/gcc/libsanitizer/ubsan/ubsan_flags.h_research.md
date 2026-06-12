# Research: sources/gcc/libsanitizer/ubsan/ubsan_flags.h

## Purpose
Declares the UBSan-specific runtime flag struct, the global flag instance accessor, and the weak `__ubsan_default_options` extension point.

## Important APIs/Data Structures
- Key types: `FlagParser`, `Flags`.
- Key APIs/symbols: `flags`.
- Key macros/constants: `UBSAN_FLAGS_H`, `UBSAN_FLAG`.

## Control Flow
This header is declarative: it materializes the `Flags` fields from the X-macro table and publishes initialization/registration functions for the parser layer.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_internal_defs.h"`, `"ubsan_flags.inc"`. Important compile/runtime gates: `UBSAN_FLAGS_H`, `UBSAN_FLAG`, `SANITIZER_INTERFACE_ATTRIBUTE`, `SANITIZER_WEAK_ATTRIBUTE`.

## Integration Points
It connects configuration consumers such as diagnostics and handlers to the single `ubsan_flags` state object. The weak C hook is also part of the public embedding story for preconfigured default options.

## Risks
Any field reorder or rename changes both parser behavior and runtime state shape. Because the fields are generated from `ubsan_flags.inc`, the header and parser implementation must stay aligned.

## Test/Build Signals
Successful inclusion across handlers, initialization, and diagnostics is the main signal. Runtime confirmation comes from options actually toggling behavior through the `flags()` accessor.
