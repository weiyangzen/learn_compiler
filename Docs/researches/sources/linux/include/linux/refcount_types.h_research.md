# Research: sources/linux/include/linux/refcount_types.h

## Purpose
This header defines the `refcount_t` storage type separately from the operation API. The split lets code reference the type without necessarily pulling in all inline refcount operations.

## Important APIs/Data Structures
`typedef struct refcount_struct { atomic_t refs; } refcount_t;` wraps an `atomic_t` counter in a distinct type. Documentation states that it saturates at `REFCOUNT_SATURATED` when used through the proper API.

## Control Flow
There is no runtime control flow in this header. It only declares the storage layout used by `refcount.h` operations and object structures embedding reference counts.

## Dependencies
The header includes `linux/types.h`, which must provide or lead to the atomic type context expected in this kernel tree.

## Integration Points
It integrates with any structure embedding `refcount_t`, while `refcount.h` provides the operations that enforce saturation and ordering semantics.

## Risks
Direct access to the embedded `atomic_t` would bypass the safety semantics. The type's safety relies on callers using the `refcount_*()` API rather than raw atomic operations.

## Test/Build Signals
Build signals include successful type use in headers that avoid full `refcount.h`. Runtime behavior is tested through `refcount.h`, not this type-only header.
