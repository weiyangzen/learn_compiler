# Research: sources/linux/tools/include/uapi/asm-generic/bitsperlong.h

## Purpose

`asm-generic/bitsperlong.h` defines generic user ABI bit-width constants for long and long long.

## Important APIs and Data Structures

Important macros are `__BITS_PER_LONG` and `__BITS_PER_LONG_LONG`. `__BITS_PER_LONG` uses compiler size macros when available and otherwise defaults to 32.

## Control Flow

There is no runtime flow. Preprocessor conditionals choose the long width definition at compile time.

## Dependencies

The header is self-contained and relies on compiler macros such as `__CHAR_BIT__` and `__SIZEOF_LONG__` when present.

## Integration Points

It is included by generic UAPI headers such as `asm-generic/unistd.h` and by arch forwarding headers when no architecture-specific bitsperlong header is selected.

## Risks

Incorrect long-width detection affects syscall numbering conditionals, bit masks, and ABI structures. Fallback to 32 bits must only apply where compiler size macros are unavailable.

## Test and Build Signals

Signals include compile-time checks on 32-bit and 64-bit toolchains and successful inclusion through `uapi/asm/bitsperlong.h`.
