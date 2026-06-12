# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/UseVectorUtilsCheck.cpp

## Purpose
Implements a check that replaces nested `llvm::to_vector(llvm::map_range(...))` and `llvm::to_vector(llvm::make_filter_range(...))` calls with `map_to_vector` or `filter_to_vector`.

## Important APIs/Data Structures
Important APIs are `UseVectorUtilsCheck`'s `IncludeInserter`, PP callback registration, matcher for outer and inner calls, and `check()` fix-it generation.

## Control Flow
The constructor configures an LLVM include sorter. PP callbacks register the include inserter. Matchers bind a `to_vector` call whose sole argument is a two-argument `map_range` or `make_filter_range`. `check()` maps the inner function name to the replacement, replaces the outer callee name, removes the inner callee and opening parenthesis, removes the inner closing parenthesis, and inserts `llvm/ADT/SmallVectorExtras.h` if needed.

## Dependencies
Depends on AST matchers, lexer utilities, `IncludeInserter`, `SourceManager`, `Token`, and LLVM dense maps.

## Integration Points
Registered as `llvm-use-vector-utils`. It coordinates AST rewriting with preprocessor include insertion.

## Risks
Fix-its depend on finding the inner call's `(` token outside macro complications. Only two exact nested patterns are supported. Qualifier and template argument preservation is limited to replacing the outer callee name range.

## Test/Build Signals
Build signal is LLVM module compilation. Tests should cover map and filter cases, existing includes, include insertion, template arguments on `to_vector`, comments, macros, and nonmatching nested calls.
