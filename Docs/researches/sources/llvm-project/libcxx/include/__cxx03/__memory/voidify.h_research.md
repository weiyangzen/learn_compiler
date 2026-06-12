# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/voidify.h

## Purpose
Provides a low-level helper for converting object addresses to `void*` suitable for placement new without invoking overloaded operators.

## Important APIs/Data Structures
`__voidify(T&)` returns a `void*` to the supplied object storage, preserving volatile handling through casts used by libc++ lifetime primitives.

## Control Flow
The helper obtains the real address and performs the necessary casts to produce a `void*`/volatile-safe placement-new target. It has no ownership behavior.

## Dependencies
Depends on libc++ configuration and address/cast support from the core headers.

## Integration Points
Used by construction helpers and legacy raw-storage facilities before placement new so object lifetime starts at the intended storage address.

## Risks
Incorrect casting can drop volatile semantics or violate strict aliasing/lifetime rules. It must also avoid user-defined address-of behavior.

## Test/Build Signals
Build signals are successful use by `construct_at` and raw storage iterators. Test signals include placement construction into normal and volatile storage and types with overloaded `operator&`.
