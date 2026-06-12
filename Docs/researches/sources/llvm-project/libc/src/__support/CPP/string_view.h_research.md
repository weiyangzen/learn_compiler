# Research: sources/llvm-project/libc/src/__support/CPP/string_view.h

## Purpose
Implements a lightweight non-owning character view.

## Important APIs/Data Structures
`cpp::string_view` stores a pointer and length and supports construction from pointer/size or C string, `data`, `size`, `empty`, iterators, indexing/front/back, remove prefix/suffix style operations, comparison, find-like helpers, and relational operators.

## Control Flow
Operations are direct pointer/length manipulations and comparisons through libc common/string helpers.

## Dependencies
Depends on `limits.h`, `src/__support/common.h`, config, and `<stddef.h>`.

## Integration Points
Used by `string`, `stringstream`, integer conversion, and many support APIs as the common non-owning string type.

## Risks
No ownership or lifetime management; unchecked indexing is caller responsibility. Behavior depends on null-terminated input for C-string construction.

## Test/Build Signals
CMake target `string_view`; tests should cover compare/find and prefix/suffix edge cases.
