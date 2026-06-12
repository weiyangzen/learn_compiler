# Research: sources/linux/tools/arch/alpha/include/uapi/asm/bitsperlong.h

## Purpose
This UAPI mirror defines the word size for Alpha tools builds.

## Important APIs/Data Structures
It sets `__BITS_PER_LONG` to `64` and includes `asm-generic/bitsperlong.h` for derived definitions.

## Control Flow
There is no runtime flow; preprocessor definitions guide compilation of UAPI consumers.

## Dependencies
It depends on the generic UAPI bits-per-long header.

## Integration Points
Tools that mirror kernel UAPI headers use this file to size long-dependent structs and ABI fields for Alpha.

## Risks
Changing the value would break ABI assumptions for Alpha. Include ordering must allow this arch header to override generic defaults.

## Test/Build Signals
Compile-time users should see `__BITS_PER_LONG == 64` when targeting Alpha.
