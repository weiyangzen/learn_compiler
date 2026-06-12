# Research: sources/llvm-project/lldb/unittests/ValueObject/DILLexerTests.cpp

## Purpose
Tests the DIL expression lexer used by ValueObject code for identifiers, operators, lookahead, and numeric literals.

## Important APIs/Data Structures
lldb_private::dil::DILLexer, Token, Token::Kind, DILLexer::Create, GetCurrentToken, Advance, LookAhead, GetCurrentTokenIdx, GetLocation, llvm::Expected.

## Control Flow
A helper lexes an input into token kind/spelling pairs. Tests cover simple identifier lexing, Token predicates, lookahead without cursor movement, multi-token expressions, valid/invalid identifiers, invalid token errors, and integer/float literal recognition including signs attached only to exponents.

## Dependencies
Depends on lldb/ValueObject/DILLexer.h, LLVM StringRef, LLVM Testing Support Error matchers, gtest, and std::string.

## Integration Points
DILLexer is an early stage for debugger expression parsing in ValueObject-related workflows; token stability matters for later parser diagnostics and semantics.

## Risks
The lexer accepts LLDB-specific identifiers such as '$pc' and '$'. Numeric lexing includes C-like hex float/exponent forms, so small grammar changes can cascade into parser behavior.

## Test/Build Signals
Gtest uses ASSERT_THAT_EXPECTED/EXPECT_THAT_EXPECTED and exact token sequences for lexing success/failure.
