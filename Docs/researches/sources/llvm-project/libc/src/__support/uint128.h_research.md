# Research: sources/llvm-project/libc/src/__support/uint128.h

## Purpose
Provides portable signed and unsigned 128-bit integer type aliases.

## Important APIs/Data Structures
Defines `UInt128` and `Int128` as compiler built-in `__uint128_t`/`__int128_t` when available, otherwise as libc `UInt<128>`/`Int<128>` big-int types.

## Control Flow
Preprocessor selection is controlled by `LIBC_TYPES_HAS_INT128`.

## Dependencies
Depends on `big_int.h` and the types property macro.

## Integration Points
Used by integer and floating-point parsers for wide arithmetic, especially Eisel-Lemire multiplication and overflow-safe conversion.

## Risks
The fallback big-int types must provide operators compatible with built-in 128-bit integers. This header defines aliases outside an explicit namespace block, relying on included macro context and type names.

## Test/Build Signals
Builds should cover targets with and without native int128. Numeric conversion tests stress multiplication, shifts, comparisons, and casts through the alias.
