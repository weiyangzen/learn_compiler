# Research: sources/linux/include/linux/unaligned/packed_struct.h

## Purpose
This header implements the low-level packed-structure method used by generic unaligned access helpers.

## Important APIs/Data Structures
It defines packed wrapper structs `__una_u16`, `__una_u32`, and `__una_u64`, plus native-endian helpers `__get_unaligned_cpu16/32/64` and `__put_unaligned_cpu16/32/64`.

## Control Flow
Each getter casts the input pointer to a packed wrapper and returns the member. Each setter casts to a packed wrapper and assigns the member.

## Dependencies
It depends on `linux/types.h` for fixed-width integer types and on the compiler honoring `__packed`.

## Integration Points
`linux/unaligned.h` uses these primitives before applying endian conversions or exposing generic macros.

## Risks
This depends on compiler packed-struct semantics. It prevents alignment faults but still requires the pointed-to object to be valid and sufficiently sized.

## Test/Build Signals
Signals are architecture builds with strict alignment and runtime protocol parsing on unaligned buffers.
