# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/CPlusPlusNameParser.cpp

## Purpose
This file implements a token-based C++ name parser used by LLDB to validate and extract pieces of demangled or user-provided C++ function/entity names. It parses full names, function definitions with or without return types, function-pointer return forms, templates, operators, ABI tags, lambdas, anonymous namespaces, qualifiers, built-in types, and `decltype`.

## Important APIs and Data Structures
Public methods implemented here are `ParseAsFunctionDefinition` and `ParseAsFullName`. Internal parser APIs include token navigation (`HasMoreTokens`, `Advance`, `TakeBack`, `ConsumeToken`, `Peek`), backtracking (`Bookmark` from the header), function parsing (`ParseFunctionImpl`, `ParseFuncPtr`), bracket/template consumption (`ConsumeArguments`, `ConsumeTemplateArgs`, `ConsumeBrackets`), special-name handling (`ConsumeAbiTag`, `ConsumeAnonymousNamespace`, `ConsumeLambda`, `ConsumeOperator`), type handling (`SkipTypeQualifiers`, `SkipFunctionQualifiers`, `ConsumeBuiltinType`, `SkipPtrsAndRefs`, `ConsumePtrsAndRefs`, `ConsumeDecltype`, `ConsumeTypename`), and range extraction (`ParseFullNameImpl`, `GetTextForRange`).

`ExtractTokens` uses `clang::Lexer` in raw mode and converts raw identifiers into keyword token kinds through a static keyword map. `ParseFullNameImpl` uses a small state machine with states `Beginning`, `AfterTwoColons`, `AfterIdentifier`, `AfterTemplate`, and `AfterOperator`.

## Control flow
Construction tokenizes the input text. `ParseAsFunctionDefinition` first tries a no-return-type function parse, then a function-pointer-return parse, then a return-type function parse, requiring complete token consumption for success. `ParseAsFullName` parses a full nested name and also requires no trailing tokens.

Parsing is conservative and uses RAII bookmarks to restore token position on failed attempts. Template argument consumption tracks nesting manually and treats `<` as a subtemplate opener only where syntactically plausible. Operator parsing recognizes overloaded operator tokens, `new`/`delete` including array forms, call/subscript operators, cast operators, and a special clang-generated `operator<<A::B>` tokenization workaround.

## Dependencies
The implementation depends on Clang token kinds, identifier table and lexer behavior, LLVM `StringMap`, `llvm::call_once`, and standard `std::optional`. It relies on `clang/Basic/TokenKinds.def` and `clang/Basic/OperatorKinds.def` macro lists to populate keywords and operator cases.

## Integration points
`CPlusPlusLanguage.cpp` uses this parser for `CxxMethodName::Parse` and `ExtractContextAndIdentifier`. It supports LLDB function lookup, breakpoint matching, demangled-name path matching, and frame/name formatting where LLDB needs structural C++ name pieces rather than raw strings.

## Risks
This is a permissive parser, not a full C++ grammar. Built-in type parsing intentionally accepts nonsensical keyword combinations, and template parsing uses heuristics for ambiguous `<` and `>` tokens. Raw lexer token locations are used to slice the original `StringRef`, so assumptions about token source locations must hold. Function pointer parsing is recursive and specialized for common demangled forms. The `operator<<` workaround mutates the token stream to recover from clang debug-info formatting.

## Test/Build Signals
Build signals include successful compilation with Clang lexer/token headers. Tests should cover simple and qualified names, templates with nested and expression-like arguments, ABI tags, overloaded operators, destructors, anonymous namespaces, lambdas, function pointer returns, return type parsing, qualifiers, decltype, and failure on trailing or malformed tokens.
