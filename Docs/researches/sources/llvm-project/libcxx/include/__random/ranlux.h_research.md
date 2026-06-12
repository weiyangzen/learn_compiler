# Research: sources/llvm-project/libcxx/include/__random/ranlux.h

## Purpose
Defines the standard ranlux engine aliases in terms of libc++ engine adaptors. It contains no algorithmic code of its own.

## Important APIs/Data Structures
Aliases are `ranlux24_base`, `ranlux48_base`, `ranlux24`, and `ranlux48`. The base engines are `subtract_with_carry_engine` specializations, and the final engines are `discard_block_engine` adaptors.

## Control Flow
There is no runtime control flow. Including the header makes the typedefs available in namespace `std` when the header is compiled.

## Dependencies
Depends on `discard_block_engine`, `subtract_with_carry_engine`, `<cstdint>`, and libc++ configuration.

## Integration Points
The aliases are part of the `<random>` named engine surface and rely directly on the behavior of the underlying engine and adaptor headers.

## Risks
Incorrect template parameters would silently alter standard engine sequences. Since this is alias-only, most risk comes from transitive changes in `subtract_with_carry_engine` or `discard_block_engine`.

## Test/Build Signals
Tests should assert alias types, min/max behavior, and known first outputs for default-seeded ranlux engines. Build signals are simple include and type-availability checks.
