# Research: sources/linux/scripts/genksyms/keywords.c

## Purpose
This file provides the reserved-word table used by the `genksyms` lexer to translate C, GNU C, kernel-specific, and export pseudo-keywords into parser token IDs.

## Important APIs/Data Structures
`struct resword` maps keyword text to parser token values. The `keywords[]` table includes C storage/type keywords, GNU spellings such as `__attribute__`, `__typeof__`, `__builtin_va_list`, x86 segment qualifiers, fixed-width vector integer spellings, and `__GENKSYMS_EXPORT_SYMBOL`. `is_reserved_word()` does a linear lookup by length and bytes.

## Control Flow
`lex.l` includes this C file directly after generated lexer rules. When the second-stage lexer sees an `IDENT`, it calls `is_reserved_word()`. A nonnegative return changes the token stream and may trigger lexer phrase modes for attributes, asm blocks, typeof expressions, static assertions, or exports.

## Dependencies
It depends on token definitions from `parse.tab.h` being visible before inclusion and on `strlen()`/`memcmp()` from libc through the including lexer source.

## Integration Points
This file is not a standalone compilation unit. It is compiled as part of `lex.lex.o`, keeping keyword token values synchronized with `parse.y`.

## Risks
The lookup is linear but the table is small. Adding keywords can affect ABI CRC stability by changing how identifiers are classified. The commented-out `attribute` case documents a compatibility risk with real field names.

## Test/Build Signals
Signals are lexer compilation with all token names defined and genksyms correctly handling declarations containing GNU attributes, typeof, restrict, static assertions, and export macros.
