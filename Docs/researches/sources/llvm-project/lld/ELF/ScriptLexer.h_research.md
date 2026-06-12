# Research: sources/llvm-project/lld/ELF/ScriptLexer.h

## Purpose

This header declares the lexer used by the ELF linker-script parser. It defines tokenization state, INCLUDE buffer handling, error location support, and the small public/protected API that `ScriptParser.cpp` uses to parse linker scripts, version scripts, dynamic lists, and `--defsym` expressions.

## Important APIs/Data Structures

`ScriptLexer::Buffer` stores the current input buffer: remaining text, filename, original begin pointer, current line number, and whether the file is under `--sysroot`. INCLUDE parsing uses separate `Buffer` instances like stack frames.

`State` controls tokenization mode:

- `Script` for normal linker-script grammar.
- `Expr` for expression parsing with C-like operators and tighter token boundaries.
- `VersionNode` for version-script and dynamic-list symbol grammar.

`Token` wraps a `StringRef` and provides boolean conversion for loops like `while (auto tok = till("}"))`.

Lexer state includes `prevTok`, `curTok`, line tracking, cached-token state, active lex state, EOF state, and `activeFilenames` for INCLUDE-cycle detection.

The API includes `setError`, `lex`, `skipSpace`, `atEOF`, `next`, `peek`, `skip`, `consume`, `expect`, `till`, and `getCurrentLocation`.

## Control Flow

The parser generally calls `peek` to inspect the next token and `next` to consume it. `peek` lazily calls `lex` and invalidates cached tokens if the lexing mode changes. `next` stores the consumed token as `prevTok` so diagnostics can report line and column. `consume`, `expect`, and `till` build structured parser operations on top of token peeking/consumption.

## Dependencies

The header depends on lld common aliases, LLVM dense sets, small vectors, string references, and memory buffers. It forward-declares `Ctx`. Within this subset, `ScriptParser.cpp` subclasses `ScriptLexer`, changes `lexState`, and uses `activeFilenames`/`curBuf` while handling INCLUDE.

## Integration Points

`ScriptLexer` is intentionally protected-oriented: it is not a standalone tokenizer API for arbitrary callers, but a base class for `ScriptParser`. Its location and error helpers are used to produce linker-script diagnostics. The lex state is directly coordinated with parser expression and version parsing, so parser functions save and restore `lexState` around grammar regions.

## Risks

Changing token boundaries can alter linker-script compatibility. Cached tokens are state-sensitive; forgetting to invalidate or restore `lexState` can make the parser reinterpret existing text incorrectly. `Buffer` lifetime relies on memory buffers remaining valid while parsing. INCLUDE-cycle detection is filename-string based, so path normalization behavior matters. Error handling treats errors like EOF, which prevents cascades but can hide follow-on parse context.

## Test/Build Signals

Compile signal comes from parser subclass access to protected members and API consistency. Behavioral tests should cover normal script tokenization, expression tokenization, version-node colon handling, quoted tokens, comments, line/column diagnostics, unclosed comments/quotes, INCLUDE nesting, INCLUDE cycles, EOF diagnostics, and mode switching around expressions and version declarations.
