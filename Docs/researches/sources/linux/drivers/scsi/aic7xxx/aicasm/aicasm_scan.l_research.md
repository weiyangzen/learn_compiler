# Research: sources/linux/drivers/scsi/aic7xxx/aicasm/aicasm_scan.l

## Purpose
This flex scanner tokenizes the aic7xxx sequencer assembler input for the companion grammar. It recognizes assembler directives, register-definition syntax, opcodes, expressions, include lines, string literals, C-style condition expressions, and C-preprocessor-like macros used while building sequencer firmware artifacts.

## Important APIs/data structures
The scanner returns `T_*` parser tokens and fills `yylval` with numbers, strings, symbols from `symtable_get()`, or expression symbols. It uses exclusive flex states such as `COMMENT`, `CEXPR`, `INCLUDE`, `STRING`, `MACRODEF`, `MACROARGLIST`, `MACROCALLARGS`, and `MACROBODY`; local buffers `string_buf`, `parren_count`, and `quote_count` drive multi-token capture. The post-lexing helper state is `include_t`, a stack entry storing the previous flex buffer, line number, and filename for nested includes.

## Control flow
Normal lexing starts in `INITIAL`, skips whitespace/comments, and emits parser tokens for directives, opcodes, punctuation, identifiers, and numeric constants. Include handling enters `INCLUDE`, emits delimiter/path tokens, and `include_file()` later switches to a new flex buffer while saving the old buffer on `include_stack`. Macro definitions enter the macro states to capture names, argument lists, and escaped-newline bodies; macro invocations call `expand_macro()`, which walks the body backwards and pushes replacement text back through `unput()`. `yywrap()` closes the current buffer/file and resumes the previous include frame, returning end-of-input only when the include stack is empty.

## Dependencies
The scanner depends on flex runtime types and functions, `aicasm_gram.h` token definitions, `aicasm.h` globals such as include search state and error helpers, and `aicasm_symbol.h` for symbol lookup and macro metadata. It also uses `../queue.h` `SLIST`/`STAILQ` macros for include and macro-argument lists, libc file APIs, POSIX regex support, and `PATH_MAX`.

## Integration points
The grammar consumes every token emitted here, including symbol pointers that are interned in the shared assembler symbol table. `include_file()` integrates with assembler include search path policy and `yyfilename`/`yylineno` diagnostics. Macro expansion relies on macro metadata populated by the parser and reinjects expanded text into the active scanner stream, so parser, lexer, and symbol-table semantics are tightly coupled.

## Risks
`string_buf` is fixed at 4096 bytes and the scanner appends without bounds checks, so long strings, condition expressions, macro bodies, or macro arguments can overflow if upstream input is not constrained. Macro expansion depends on reverse `unput()` ordering and regex submatches, which is fragile around nested calls and argument names that overlap. Include and macro paths allocate memory and buffers across scanner state transitions, making error-path cleanup important. The scanner also deletes an uninitialized symbol when disambiguating `WORD(`, so symbol lifetime assumptions must stay aligned with `symtable_get()`/`symbol_delete()`.

## Test/build signals
A useful build signal is successful generation of the aicasm scanner and parser outputs and successful assembly of existing `.seq`/`.reg` inputs. Functional tests should cover nested includes, quoted versus angle includes, duplicate spaces in `if(...)` expressions, octal/decimal/hex numbers, macro definitions with and without arguments, escaped macro-body newlines, and invalid-character diagnostics.
