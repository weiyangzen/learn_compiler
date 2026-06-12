# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/MisplacedOperatorInStrlenInAllocCheck.cpp

## Purpose
Implements detection of allocation sizes where arithmetic is applied to the argument of `strlen`/`wcslen` instead of to the returned length, such as allocating for `strlen(ptr + 1)` when the likely intent is `strlen(ptr) + 1`.

## Important APIs/Data Structures
The matcher binds allocation calls as `Alloc`, the misplaced binary operator as `BinOp`, and the length call as `StrLen`. `check` extracts source text for the length call and operands to build a replacement fix-it.

## Control Flow
`registerMatchers` recognizes `strlen`/`wcslen` calls with binary pointer arithmetic in their argument when used as allocation sizes for allocation functions. `check` reconstructs the corrected expression by moving the binary operator outside the length call and emits a warning with replacement.

## Dependencies
Depends on `ASTContext`, `ASTMatchFinder`, and `Lexer`. It uses function name matchers for allocation and string-length functions, binary operator AST nodes, and token-range source extraction.

## Integration Points
Integrated as an AST/fix-it check for C allocation idioms. It overlaps conceptually with allocation-size bugprone checks but focuses on string-length argument arithmetic.

## Risks
Fix-it reconstruction is source-text based and can be fragile with macros, comments, overloaded functions, casts, or unusual formatting. The intent heuristic may be wrong when the programmer really wants the shortened string length.

## Test/Build Signals
Tests should cover `malloc(strlen(p + 1))`, `calloc`/`realloc` variants, wide-character forms, already-correct `strlen(p) + 1`, non-allocation uses, macro arguments, and fix-it output. Build signals include `Lexer::getSourceText` range stability.
