# Research: sources/gcc/libsanitizer/tsan/tsan_stack_trace.h

## Purpose
Declares `VarSizeStackTrace`, the ThreadSanitizer-owned extension of `StackTrace` that can allocate a variable-sized PC buffer on demand.

## Important APIs/Data Structures
- Key types: `VarSizeStackTrace`.
- Key macros/constants: `TSAN_STACK_TRACE_H`.

## Control Flow
As a header, it mainly defines the ownership and method contract: initialize from an existing PC array, optionally add an extra top frame, and reverse the current order in place.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_stacktrace.h"`, `"tsan_defs.h"`. Important compile/runtime gates: `TSAN_STACK_TRACE_H`.

## Integration Points
The type is the common currency between stack capture, trace replay, and reporting code. It gives TSan a runtime-owned alternative to the fixed buffer strategies in `sanitizer_common`.

## Risks
The main risk is accidental copying or lifetime misuse, which is why copy construction and assignment are declared private. Any code assuming `StackTrace` semantics without honoring the owned buffer could leak or double-free.

## Test/Build Signals
This header is a structural dependency for multiple TSan translation units. Build success depends on it remaining layout-compatible with `StackTrace` inheritance and on callers respecting the no-copy contract.
