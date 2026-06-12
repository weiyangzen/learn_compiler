# Research: sources/linux/scripts/genksyms/lex.l

## Purpose
This Flex lexer tokenizes preprocessed C input for `genksyms`. It preserves declaration tokens as linked lists while collapsing attributes, asm blocks, bracket/brace blocks, initializer expressions, typeof expressions, and static assertions into phrase tokens for the parser.

## Important APIs/Data Structures
The generated base lexer is exposed internally as `yylex1()`, while the public second-stage lexer is `yylex()`. Static lexer state tracks phrase modes such as `ST_NORMAL`, `ST_ATTRIBUTE`, `ST_ASM`, `ST_TYPEOF`, `ST_BRACKET`, `ST_BRACE`, and `ST_EXPRESSION`. `_APP()` builds `struct string_list` nodes and tags known enum constants by calling `find_symbol()`.

## Control Flow
Flex rules recognize identifiers, numbers, strings, chars, filename line markers, and multi-character operators. `yylex()` consumes base tokens, updates file and line state from `# line "file"` markers, appends tokens into the semantic token list, and changes lexer mode when it enters constructs the grammar does not need to parse deeply.

## Dependencies
It depends on `genksyms.h`, generated `parse.tab.h`, and directly included `keywords.c`. It also depends on parser feedback through `dont_want_type_specifier` to decide whether an identifier should become a `TYPE`.

## Integration Points
`parse.y` receives `yylval` as a pointer into the token list and uses the phrase tokens to keep declarations parseable. `genksyms.c` provides typedef/enum lookup and location globals.

## Risks
The lexer is stateful and parser-sensitive; incorrect `dont_want_type_specifier` handling can misclassify identifiers. Phrase collapsing hides expression detail by design. Source-file detection controls whether compound definitions are recorded or only referenced.

## Test/Build Signals
Signals include successful flex generation, parser acceptance of real preprocessed kernel declarations, useful file:line diagnostics, and stable CRCs with attributes, asm, arrays, initializers, and static assertions present.
