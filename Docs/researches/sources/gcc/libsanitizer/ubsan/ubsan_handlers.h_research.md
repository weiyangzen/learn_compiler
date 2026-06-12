# Research: sources/gcc/libsanitizer/ubsan/ubsan_handlers.h

## Purpose
Declares the compiler-facing ABI for the core UBSan handlers and the metadata records passed in by instrumented code.

## Important APIs/Data Structures
- Key types: `TypeMismatchData`, `AlignmentAssumptionData`, `OverflowData`, `ShiftOutOfBoundsData`, `OutOfBoundsData`, `UnreachableData`, `VLABoundData`, `FloatCastOverflowData`, `FloatCastOverflowDataV2`, `InvalidValueData`, and 13 more.
- Key APIs/symbols: `RECOVERABLE`.
- Key macros/constants: `UBSAN_HANDLERS_H`, `UNRECOVERABLE`, `RECOVERABLE`.

## Control Flow
The header uses `RECOVERABLE` and `UNRECOVERABLE` macros to stamp out both normal and `_abort` variants for most checks, while also defining the data layouts that Clang expects to embed in instrumented binaries.

## Dependencies
Visible source dependencies: `"ubsan_value.h"`. Important compile/runtime gates: `UBSAN_HANDLERS_H`, `SANITIZER_INTERFACE_ATTRIBUTE`.

## Integration Points
This is an ABI contract shared with compiler code generation, not just a local header. The data records such as `TypeMismatchData`, `OverflowData`, and `CFICheckFailData` must stay aligned with what Clang emits.

## Risks
Changing field order or exported symbol names here breaks existing instrumented programs. The comments that mention keeping enums in sync with Clang source are operationally important, not optional documentation.

## Test/Build Signals
The strongest signal is compatibility with compiler-emitted references and successful linking of every declared handler symbol. Runtime validation comes from every UBSan check category exercising the right data layout.
