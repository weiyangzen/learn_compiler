# Research: sources/llvm-project/lld/ELF/ScriptLexer.cpp

## Purpose

This file implements the ELF linker-script lexer. It converts script text into tokens while preserving enough source-location information for diagnostics, supports three tokenization modes, skips comments and whitespace, tracks INCLUDE state, detects sysroot-related buffers, and provides parser conveniences for consuming expected tokens.

## Important APIs/Data Structures

`ScriptLexer::Buffer::Buffer` initializes a buffer from `MemoryBufferRef`, records filename and begin pointer, and marks `isUnderSysroot` when the buffer's path is under `ctx.arg.sysroot`.

`ScriptLexer` methods implemented here include:

- `getLine`, `getColumnNumber`, and `getCurrentLocation` for diagnostics.
- `setError` for first-error reporting with source line and caret.
- `lex` for tokenization.
- `skipSpace` for whitespace, C-style block comments, and `#` line comments.
- `atEOF`, `next`, `peek`, `consume`, `skip`, `expect`, and `till` for parser control.

The lexer uses `prevTok`, `curTok`, `prevTokLine`, `curTokState`, and `lexState` to coordinate cached token handling and diagnostics.

## Control Flow

`peek` is the lazy entry point. If a cached token was produced in a different lex state, it rewinds `curBuf.s` to the cached token and clears the cache. If no cached token exists, it calls `lex`.

`lex` repeatedly skips whitespace/comments and then chooses a token rule. Quoted strings remain quoted in the returned token so glob contexts can distinguish quoted literal patterns from unquoted globs. Script and expression modes recognize compound assignment operators. Script mode accepts a broad character set suitable for filenames and section names. Expression mode uses a narrower identifier set plus multi-character operators. Version-node mode treats `:` as a boundary except in C++ scope `::`.

`next` consumes `peek`, updates previous-token location state, and clears the cached token. `expect` emits diagnostics for mismatches or unexpected EOF. `till` consumes until a requested delimiter and reports EOF if the delimiter is missing.

## Dependencies

The file depends on `ScriptLexer.h`, configuration state, LLVM `Twine`, error handling, filesystem, and path utilities. It reads `ctx.arg.sysroot` and `errCount(ctx)`, and emits diagnostics through lld error helpers. Its only listed direct consumer is `ScriptParser.cpp`.

## Integration Points

The parser relies on lex-state changes for expressions and version scripts. INCLUDE handling in the parser swaps `curBuf` while preserving lexer state, and this lexer supplies active filename tracking and EOF behavior. `Buffer::isUnderSysroot` feeds `ScriptParser::addFile` behavior for absolute paths in sysroot-loaded scripts.

## Risks

The lexer intentionally favors simple compatibility over complete GNU linker cloning. Small token-character changes can affect parsing of filenames, section patterns, operators, version scopes, and quoted globs. `#` comments and `/* */` comments update line counts differently; bad line tracking directly harms diagnostics. `atEOF` returns true on any prior error, so parser loops stop after the first error. The sysroot equivalence check uses filesystem queries and may report differently across path forms.

## Test/Build Signals

Behavioral signals include correct parsing of quoted and unquoted tokens, assignment operators, expression operators, `extern "C++"` version names, comments, EOF handling, unclosed quote/comment errors, line/column caret diagnostics, sysroot INCLUDE behavior, and parser recovery after an included buffer reaches EOF. Build signal is ordinary C++ compilation plus successful parser use of protected members.
