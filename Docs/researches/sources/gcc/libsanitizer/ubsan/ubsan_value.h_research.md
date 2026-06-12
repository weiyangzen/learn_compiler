# Research: sources/gcc/libsanitizer/ubsan/ubsan_value.h

## Purpose
Defines the data model used by instrumented code to pass source locations, type descriptors, and runtime values into the UBSan handlers.

## Important APIs/Data Structures
- Key types: `SourceLocation`, `TypeDescriptor`, `Kind`, `Value`.
- Key APIs/symbols: `SourceLocation`, `Filename`, `isInvalid`, `acquire`, `isDisabled`, `getFilename`, `getLine`, `getColumn`, `getTypeName`, `getKind`, `isIntegerTy`, `isBitIntTy`, and 14 more.
- Key macros/constants: `UBSAN_VALUE_H`, `HAVE_INT128_T`.

## Control Flow
This header encodes the ABI contract: `SourceLocation` supports one-time atomic acquisition for deduplication, `TypeDescriptor` explains how a `ValueHandle` should be interpreted, and `Value` offers typed decoding helpers for integers and floats.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_atomic.h"`, `"sanitizer_common/sanitizer_common.h"`. Important compile/runtime gates: `UBSAN_VALUE_H`.

## Integration Points
Compiler-generated instrumentation and nearly every runtime handler depend on these layouts. The header therefore bridges compile-time metadata emission and runtime diagnostic decoding.

## Risks
This is one of the most ABI-sensitive files in UBSan. Field layout, bit-width interpretation, or acquire semantics drift would invalidate existing instrumented binaries or break deduplication of source locations across threads.

## Test/Build Signals
The signal is broad: all UBSan handlers and compiler-emitted metadata must agree with this header. Runtime validation comes from every handler family that prints source locations or operand values.
