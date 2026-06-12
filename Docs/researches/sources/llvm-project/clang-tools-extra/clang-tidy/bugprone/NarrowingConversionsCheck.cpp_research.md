# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/NarrowingConversionsCheck.cpp

## Purpose
Implements a configurable check for narrowing conversions among builtin integer, floating, and boolean types in implicit casts and compound assignment operations.

## Important APIs/Data Structures
Important data structures include `IntegerRange`, APValue/APFloat/APSInt helpers, `hasAnyType`, `hasIntBitwidth`, and a family of `handle*` methods for each conversion category. Options include integer narrowing, integer-to-floating narrowing, floating narrowing, template instantiation warnings, equivalent-bit-width handling, ignored source types, and pedantic constant handling.

## Control Flow
`registerMatchers` binds builtin-to-builtin implicit casts as `cast` and compound assignments as `binary_op`, excluding casts inside explicit casts, ceil/floor calls, ignored source types, selected bitfield promotions, and template instantiations unless configured. `check` dispatches to `handleImplicitCast` or `handleBinaryOperator`; those functions classify cast kinds, handle conditional operators branch-wise, inspect constants, compare ranges, and emit category-specific diagnostics.

## Dependencies
Depends on `../utils/OptionsUtils.h`, `ASTContext`, `Expr`, `Type`, `ASTMatchFinder`, `ASTMatchers`, `APSInt`, `STLExtras`, `SmallString`, and `<cstdint>`. It uses Clang builtin types and LLVM arbitrary-precision numeric APIs.

## Integration Points
Integrated as a major AST clang-tidy check with many user options. It stores all options and uses `utils::options::parseStringList` for ignored type names.

## Risks
The check balances language rules and usability: unsigned conversions are intentionally not warned in some cases, equivalent-width suppression is configurable, and bitfield promotions are suppressed for a specific pattern. Constant evaluation and source-type ignore matching can miss aliases or dependent expressions.

## Test/Build Signals
Tests should cover every conversion category, constants in and out of range, conditional operators, compound assignments, bitfields, ignored types, template-instantiation option, equivalent-width option, pedantic constants, and ceil/floor exclusions. Build signals include APFloat semantics and Clang cast-kind API compatibility.
