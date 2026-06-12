# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/CPlusPlusNameParser.h

## Purpose
This header declares `CPlusPlusNameParser`, a lightweight parser that tokenizes C++ name strings and exposes parsed function or entity-name components to the C++ language plugin.

## Important APIs and Data Structures
The public API is the constructor, `ParseAsFunctionDefinition`, and `ParseAsFullName`. `ParsedName` stores `basename` and `context`. `ParsedFunction` stores `ParsedName name`, `arguments`, `qualifiers`, and `return_type`. Internal state includes the source `m_text`, `m_tokens`, and `m_next_token_index`.

Internal helper structures include `Range`, `ParsedNameRanges`, and `Bookmark`. `Bookmark` saves the token index and automatically restores it unless `Remove()` is called, enabling backtracking without explicit cleanup at each failure point.

## Control flow
The constructor calls `ExtractTokens`. Public parse methods reset the token cursor and invoke private parsing routines. Private methods consume tokens for bracketed regions, templates, anonymous namespaces, lambdas, operators, type qualifiers, built-in types, pointer/reference modifiers, full typenames, and ABI tags.

## Dependencies
The header includes Clang `Lexer`, LLVM `SmallVector` and `StringRef`, LLDB `ConstString` and private declarations, plus `<optional>`. It references `clang::Token` and `clang::tok::TokenKind` directly in private parser methods.

## Integration points
`CPlusPlusLanguage` uses this parser to parse demangled method names and extract context/identifier pairs. It is part of LLDB's C++ symbol matching and display-name logic.

## Risks
The parser returns `StringRef` slices into `m_text`, so parsed results are valid only while the parser object and its input storage are alive. The parser is intentionally specialized and private to LLDB's name needs, not a complete reusable C++ parser. Backtracking depends on correct `Bookmark::Remove()` calls in success paths.

## Test/Build Signals
Build validation comes from compiling the implementation against Clang lexer APIs. Tests should validate returned `StringRef` components, cursor restoration after failed parses, and parser behavior for all supported C++ name forms listed in the comments.
