# Research: sources/linux/scripts/dtc/dtc-lexer.l

## Purpose
This flex lexer tokenizes device tree source for the DTC parser. It recognizes DTS keywords, labels, references, strings, integer and character literals, byte strings, property/node names, includes, comments, and preprocessor line directives.

## Important APIs/Data Structures
Lexer states are `BYTESTRING`, `PROPNODENAME`, and `V1`. Token values are written into Bison `yylval` using `struct data`, integers, bytes, labels, and property/node names. `YY_USER_ACTION` updates source positions. Helpers are `push_input_file()`, `pop_input_file()`, and `lexical_error()`.

## Control Flow
The lexer processes `/include/` by pushing a new source file buffer, handles EOF by popping include buffers, converts strings and character literals through `data_copy_escape_string()`, enters `BYTESTRING` after `[`, enters `PROPNODENAME` after `{`, `;`, and delete/omit keywords, and returns punctuation or named tokens to the parser.

## Dependencies
It depends on flex, generated `dtc-parser.tab.h`, `dtc.h`, `srcpos.h`, and source-file stack APIs such as `srcfile_push()` and `srcfile_pop()`.

## Integration Points
The generated lexer is built into the `dtc` host tool and feeds `dtc-parser.y`. Source position tracking drives parser and check diagnostics. Include handling supports DTS `/include/` syntax in addition to C preprocessor line directives.

## Risks
The comment warns `YY_USER_ACTION` would break if `yyless()` or `yyunput()` were introduced. Lexical rules are state-sensitive, so parser grammar changes can require scanner state updates. Unexpected identifiers in V1 mode are converted to literal zero after reporting an error to continue diagnostics.

## Test/Build Signals
Signals are correct tokenization of DTS files, nested include handling, accurate source positions, and lexical errors for invalid literals or unexpected identifiers. Tests should cover labels, path and phandle references, `/incbin/`, byte strings, `/delete-*`, `/omit-if-no-ref/`, and `#line` directives.
