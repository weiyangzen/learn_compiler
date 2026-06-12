# Research: sources/linux/scripts/genksyms/genksyms.h

## Purpose
This header defines the shared ABI between the `genksyms` parser, lexer, and main symbol database. It centralizes symbol namespaces, token-list storage, parser semantic type, and exported helper prototypes.

## Important APIs/Data Structures
`enum symbol_type` distinguishes normal symbols, typedefs, enums, structs, unions, and enum constants. `enum symbol_status` tracks unchanged, newly defined, and modified reference states. `struct string_list` stores reversed token lists with a symbol tag and source-file marker. `struct symbol` stores hashtable linkage and all metadata needed for expansion and dump output.

## Control Flow
The header does not execute logic, but it shapes control flow by setting `YYSTYPE` to `struct string_list **`, allowing yacc grammar actions to splice token-list nodes directly. Global parser/lexer state includes `cur_line`, `cur_filename`, `in_source_file`, and `dont_want_type_specifier`.

## Dependencies
It includes `stdbool.h`, `stdio.h`, and script `list_types.h` for `hlist_node`. Allocation macros use `malloc`, `strdup`, `fprintf`, and `exit`, relying on users including standard allocation headers.

## Integration Points
Included by `genksyms.c`, `lex.l`, and `parse.y`. Its prototypes are the narrow contract used when the lexer classifies identifiers, the parser records declarations, and the main tool expands exported symbols.

## Risks
The allocation helpers are statement expressions and therefore GNU C-specific. Parser semantic typing is tightly coupled to grammar actions. Mis-tagged `string_list` nodes alter CRC expansion semantics.

## Test/Build Signals
Signals are successful host compilation of generated lexer/parser and no type mismatch around `YYSTYPE`, `struct hlist_node`, or parser helper prototypes.
