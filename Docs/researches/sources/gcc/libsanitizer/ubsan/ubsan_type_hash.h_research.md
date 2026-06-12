# Research: sources/gcc/libsanitizer/ubsan/ubsan_type_hash.h

## Purpose
Declares UBSan’s dynamic-type inspection and type-hash interfaces for vptr and CFI-related checks.

## Important APIs/Data Structures
- Key types: `DynamicTypeInfo`.
- Key APIs/symbols: `DynamicTypeInfo`, `isValid`, `getMostDerivedTypeName`, `getOffset`, `getSubobjectTypeName`.
- Key macros/constants: `UBSAN_TYPE_HASH_H`.

## Control Flow
The header defines the `DynamicTypeInfo` value object, the public query functions, cache constants, and the interface for ABI-specific type-info equality checks.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_common.h"`. Important compile/runtime gates: `UBSAN_TYPE_HASH_H`, `SANITIZER_INTERFACE_ATTRIBUTE`.

## Integration Points
It is shared between the C++ handler layer and the ABI-specific implementations. The exported cache array is also a compiler/runtime contract for fast-path vptr checks.

## Risks
The constants here, especially cache size and vptr offset sanity limits, directly affect false-negative/false-positive balance and performance. Any ABI-specific implementation must honor the semantics encoded in this interface.

## Test/Build Signals
Successful inclusion by both handlers and backend implementations is the main signal. Runtime behavior shows up in vptr-check precision and stability.
