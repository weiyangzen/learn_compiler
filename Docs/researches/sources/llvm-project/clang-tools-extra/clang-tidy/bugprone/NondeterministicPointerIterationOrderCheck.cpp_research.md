# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/NondeterministicPointerIterationOrderCheck.cpp

## Purpose
Implements detection of iteration or sorting over containers of pointers where observable order depends on pointer values and is therefore nondeterministic across runs or processes.

## Important APIs/Data Structures
The matcher binds range-for statements as `cxxForRangeStmt`, range initializers as `rangeinit`, records as `recorddecl`, and sorting calls as `sortsemantic`. Diagnostics use source ranges for the range initializer or sort call.

## Control Flow
`registerMatchers` detects range-for loops over pointer element containers and calls to sort-like algorithms or member sort operations on pointer ranges. `check` distinguishes iteration from sorting matches and emits the appropriate warning.

## Dependencies
Depends on the local header and `Lexer`. It uses range-for AST nodes, standard algorithm names, container record fields, iterator/range expressions, and source ranges.

## Integration Points
Integrated as a C++ AST check with `TK_IgnoreUnlessSpelledInSource` traversal from the header. It focuses on user-written iteration/sort syntax and standard library idioms.

## Risks
The check can warn on code where pointer address order is intentionally used, and may miss custom containers or custom sort wrappers. Determining element pointerness through container internals is necessarily pattern based.

## Test/Build Signals
Tests should cover range-for over pointer containers, non-pointer containers, `std::sort` and related algorithms, member sort, explicit comparators, custom containers, and traversal of spelled source only. Build signals include matcher compatibility for C++ range-for and call expressions.
