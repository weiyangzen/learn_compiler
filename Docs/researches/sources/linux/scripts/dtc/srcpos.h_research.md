# Research: sources/linux/scripts/dtc/srcpos.h

## Purpose
`srcpos.h` declares dtc's source-file and source-position interface, including the parser location type used by bison/flex integration.

## Important APIs/Data Structures
- `struct srcfile_state` stores an open file, file name, directory, current line/column, and previous stack frame.
- `struct srcpos` stores first/last line and column, a source-file pointer, and an optional chained next position.
- `YYLTYPE` is defined as `struct srcpos`.
- `YYLLOC_DEFAULT` maps parser RHS locations into a current LHS source span.
- Declares file-stack, search-path, position-copy/format/free, diagnostic, and line-directive functions.

## Control Flow
The header itself only defines `YYLLOC_DEFAULT` control flow. For non-empty grammar reductions it copies the first token's starting position and last token's ending position; for empty reductions it uses the previous location's end point. In both cases it clears `next`.

## Dependencies
- Includes `<stdio.h>`, `<stdbool.h>`, and `util.h`.
- Implementation lives in `srcpos.c`.
- Used by parser and lexer code through the `YYLTYPE` contract.

## Integration Points
- Bison-generated parser code uses `YYLTYPE` and `YYLLOC_DEFAULT`.
- dtc diagnostics use the declared formatting and error helpers.
- Source include handling and dependency generation are exposed through this header to the compiler front end.

## Risks
- Parser location semantics depend on this macro; changing it can alter every diagnostic span.
- `struct srcpos` stores pointers to source-file state, so lifetime assumptions must match `srcpos.c`'s intentional leakage/copying strategy.
- `PRINTF` attributes come from `util.h`; include order must preserve that macro definition.

## Test/Build Signals
- Build signal: generated parser and lexer compile with `YYLTYPE` as `struct srcpos`.
- Diagnostic signal: grammar reductions report expected first and last source locations.
- API signal: callers can include this header without separately declaring `FILE`, `bool`, or `PRINTF`.
