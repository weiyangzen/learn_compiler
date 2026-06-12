# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/MisplacedPointerArithmeticInAllocCheck.cpp

## Purpose
Implements detection of pointer arithmetic applied to the result of an allocation call instead of to the allocation size argument, a pattern that can allocate too little memory and then return an offset pointer.

## Important APIs/Data Structures
The matcher binds the problematic expression as `PtrArith`. `check` uses source text and fix-it hints to remove arithmetic from the allocation result and insert it into the allocation argument.

## Control Flow
`registerMatchers` finds allocation call results participating in pointer arithmetic. `check` extracts the operator and operand text, emits a diagnostic, and proposes moving the arithmetic into the allocation call's size expression.

## Dependencies
Depends on `ASTContext`, `ASTMatchFinder`, and `Lexer`. It uses call expression matching for allocation functions, binary pointer arithmetic, and token-source manipulation.

## Integration Points
Integrated as an AST fix-it check over C allocation APIs. It produces direct source edits, so it must coordinate with clang-tidy's fix-it machinery.

## Risks
Source-text rewrites are sensitive to nested calls, macros, casts, and formatting. Some code may intentionally offset an allocation result, though that is usually unsafe because it loses the original pointer needed for deallocation.

## Test/Build Signals
Tests should cover `malloc(n) + k`, `k + malloc(n)`, `calloc`/`realloc` forms if matched, correct allocation arithmetic, macro locations, casts, and fix-it text. Build signals include allocation matcher and lexer API compatibility.
