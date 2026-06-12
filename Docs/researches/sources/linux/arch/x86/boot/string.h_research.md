# Research: sources/linux/arch/x86/boot/string.h

## Purpose
Declares the setup-local string and conversion helpers while also steering most raw `memcpy`/`memset`/`memcmp` calls toward compiler builtins by default.

## Important APIs/Data Structures
- Declares `memcpy`, `memmove`, `memset`, `memcmp`, `bcmp`, and the higher-level string and numeric conversion helpers.
- Undefines inherited macro forms first, then redefines `memcpy`, `memset`, and `memcmp` to compiler builtins for ordinary callers.

## Control Flow
The header first clears any prior macro definitions from architecture headers, publishes the function prototypes, then remaps common memory operations back to builtins so callers get inline code unless they explicitly need the real function symbol. Other helpers like `simple_strtoull` and `boot_kstrtoul` remain ordinary declarations.

## Dependencies
Depends on standard type definitions already in scope through surrounding setup headers. Implementations live in `boot/string.c` and, for some memory primitives in other contexts, assembly helpers.

## Integration Points
Included across the setup and early boot code whenever string or simple numeric parsing support is needed. It also coordinates symbol naming with the implementation that temporarily undefines these macros again.

## Risks
The builtin remapping means callers need to be aware that taking the address of `memcpy` or relying on symbol interposition will not behave like ordinary C code. Keeping the header and implementation in sync is important because both deliberately play macro games around the same names.

## Test/Build Signals
Build signal is consistent preprocessing and no conflicting macro/prototype definitions. Runtime signal is indirect through correct string handling and efficient builtin expansion where expected.
