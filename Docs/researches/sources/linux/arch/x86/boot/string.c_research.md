# Research: sources/linux/arch/x86/boot/string.c

## Purpose
Provides the basic string, memory-compare, and integer-parsing helpers used by setup code. It is a compact standalone alternative to the full kernel string library.

## Important APIs/Data Structures
- Primitive comparisons and searches include `memcmp`, `bcmp`, `strcmp`, `strncmp`, `strnlen`, `strlen`, `strstr`, and `strchr`.
- Numeric helpers include `simple_strtoull`, `simple_strtol`, `_kstrtoull`, `kstrtoull`, `_kstrtoul`, and `boot_kstrtoul`.
- Internal helpers `_parse_integer_fixup_radix`, `_parse_integer`, and `__div_u64*` support radix handling and overflow-aware conversion.

## Control Flow
Callers use the simple helpers for early command-line parsing and formatting. For more structured numeric conversion, the `kstrto*` path first fixes up the base, then walks digits while tracking overflow and termination conditions, returning both a parsed value and success/failure metadata. The memory-compare path uses `repe cmpsb`, while most string operations stay in straightforward C loops.

## Dependencies
Depends on local `ctype.h`, simple integer limits from the generic headers, and a few inline assembly instructions for compare/divide helpers.

## Integration Points
This file underpins early command-line parsing, option decoding in the serial console, and numeric input handling in several setup and compressed-boot helpers.

## Risks
The file implements only the subset of string and conversion behavior early boot needs; callers must not assume full libc semantics. The comment above `_parse_integer` is explicit that the internal helper is not a stable general-purpose API.

## Test/Build Signals
Build signal is successful standalone linkage without the normal kernel string library. Runtime signal is correct parsing of boot arguments and numeric fields during setup.
