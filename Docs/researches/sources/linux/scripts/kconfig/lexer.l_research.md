# Research: sources/linux/scripts/kconfig/lexer.l

## Purpose
`lexer.l` is the Flex lexer for Kconfig syntax. It tokenizes keywords, symbols, string literals, assignment values, help text, expressions, comments, and included source files for the Bison parser.

## Important APIs/Data Structures
- Public lexer/file APIs include `yylex()`, `zconf_starthelp()`, `zconf_fopen()`, `zconf_initscan()`, and `zconf_nextfile()`.
- `cur_filename` and `cur_lineno` report parser-facing source location.
- `struct buffer` stores nested include state: parent buffer, Flex buffer state, line number, filename, and include source line.
- Start conditions `ASSIGN_VAL`, `HELP`, and `STRING` handle context-sensitive lexing.
- `text`, `text_size`, and `text_asize` buffer accumulated strings/help text.

## Control Flow
The first-stage lexer `yylex1()` is generated from token rules. The public `yylex()` filters duplicate end-of-line tokens, updates parser line numbers at statement starts, and switches into assignment-value mode after `WORD =`, `WORD :=`, or `WORD +=`. String mode accumulates quoted text with escapes and dollar expansion. Help mode tracks indentation and returns `T_HELPTEXT` when help indentation ends. EOF handling unwinds include buffers or terminates the parse.

`zconf_initscan()` opens the root Kconfig file and initializes location state. `zconf_nextfile()` pushes the current Flex buffer, opens an included file, checks recursive inclusion, and updates filename/line state. `zconf_endfile()` restores the parent buffer.

## Dependencies
The lexer depends on Flex, `parser.tab.h` token definitions, `lkc.h`, `preprocess.h` for dollar/macro expansion, `xalloc.h`, and `file_lookup()` for stable source names. It uses `SRCTREE` to search source files outside the object tree.

## Integration Points
The parser consumes its tokens and semantic strings via `yylval.string`. Menu construction uses `cur_filename` and `cur_lineno` set here. Preprocessor expansion integrates with Kconfig macro/function handling. Source statements in Kconfig flow through `zconf_nextfile()`.

## Risks
Context-sensitive newline handling is fragile because Kconfig treats newline as statement termination except for escaped lines and special states. Help indentation calculation must match historical behavior. String and macro expansion push unused input back into Flex, which is easy to break. Recursive include detection compares names from the include stack and must stay aligned with `file_lookup()`.

## Test/Build Signals
Signals include successful parser generation and Kconfig parsing with nested `source`, quoted strings, assignments, comments, escaped newlines, macro expansions, and multi-line help. Negative tests should cover missing include files, recursive inclusion, unsupported characters, missing final newline, and malformed multi-line strings.
