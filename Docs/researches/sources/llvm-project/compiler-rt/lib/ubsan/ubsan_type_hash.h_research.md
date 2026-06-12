# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_type_hash.h

## Purpose

`ubsan_type_hash.h` declares the dynamic type hashing and vptr-cache interface used by C++ UBSan checks.

## Important APIs and Data Structures

Important APIs are `HashValue`, `DynamicTypeInfo`, `getDynamicTypeInfoFromObject()`, `getDynamicTypeInfoFromVtable()`, `checkDynamicType()`, exported `__ubsan_vptr_type_cache`, and `checkTypeInfoEquality()`.

## Control Flow

Handlers use object/vtable inspection to obtain dynamic type info, compare it against expected type info, and update or consult the cache using `Hash % VptrTypeCacheSize`.

## Dependencies

It depends on sanitizer common integer types and ABI-specific implementations for object layout inspection.

## Integration Points

The header connects C++ dynamic type handlers, Itanium/Windows ABI files, and compiler-generated vptr cache probes.

## Risks

Constants such as cache size and maximum offset-to-top shape both ABI behavior and corruption defenses. Misinterpreting vtable layout can crash while reporting UB.

## Test and Build Signals

Runtime signals include valid objects passing dynamic type checks, invalid vptrs yielding diagnostic type info when possible, and cache array symbols visible to instrumented code.
