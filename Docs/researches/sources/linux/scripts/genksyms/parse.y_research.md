# Research: sources/linux/scripts/genksyms/parse.y

## Purpose
This Bison grammar parses global C declarations for `genksyms` and records the subset of declaration/type information needed to compute symbol version CRCs. It ignores implementation details that should not affect module ABI.

## Important APIs/Data Structures
Grammar actions manipulate `struct string_list **` semantic values. Static state tracks `is_typedef`, `is_extern`, `current_name`, and reusable `decl_spec`. Helper functions `remove_node()`, `remove_list()`, and `record_compound()` rewrite token lists and register named structs, unions, and enums through `add_symbol()`.

## Control Flow
Each declaration resets parser state, then grammar branches parse typedefs, simple declarations, function definitions, asm statements, exports, static assertions, and recoverable errors. Completed declarators call `add_symbol()` as normal symbols or typedefs. Compound definitions call `record_compound()`, while `EXPORT_SYMBOL_KEYW '(' IDENT ')'` calls `export_symbol()`.

## Dependencies
It depends on token definitions produced with `lex.l`, parser allocation/list helpers from `genksyms.h`, and `genksyms.c` symbol APIs. It assumes the lexer has already collapsed attributes, expressions, braces, and brackets into phrase tokens.

## Integration Points
The grammar is built into `parse.tab.o` and linked into `genksyms`. It is the bridge between preprocessed C declarations and the symbol database used for CRC generation.

## Risks
It parses only the C surface needed for ABI checksums, so unsupported syntax goes through error productions or phrase collapsing. The global `current_name` model can reject unexpected multi-name constructs. Storage class and parameter-name filtering intentionally affect checksum content.

## Test/Build Signals
Signals are Bison generation without conflicts severe enough to break builds, real kernel declarations parsing during module builds, and `EXPORT_SYMBOL` entries producing CRC output.
