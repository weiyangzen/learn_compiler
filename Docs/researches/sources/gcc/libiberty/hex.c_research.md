# Research: sources/gcc/libiberty/hex.c

## Purpose
Initializes or defines the lookup table backing libiberty's `hex_p` and `hex_value` macros.

## Important APIs/Data Structures
Exports `hex_init` and defines the `_hex_value` array used by the macros in headers. The array maps all possible unsigned-char values plus `EOF` handling space to either a nibble value or `_hex_bad`.

## Control Flow
On ASCII hosts the table is compiled in as a constant and `hex_init` is effectively a no-op. On non-ASCII hosts `hex_init` fills the array programmatically by classifying each code point.

## Dependencies
Depends on `libiberty.h`, `safe-ctype.h`, and `config.h`. It assumes `EOF == -1`, enforced by a preprocessor error.

## Integration Points
Any code using the `hex_p`/`hex_value` macros relies on this file to provide the lookup storage and optional initialization routine.

## Risks
Callers on non-ASCII systems must ensure `hex_init` runs before using the macros. The table is intentionally character-set-specific rather than locale-driven.

## Test/Build Signals
There are no local tests. Build-time assertions and host-charset configuration are the main correctness signals.
