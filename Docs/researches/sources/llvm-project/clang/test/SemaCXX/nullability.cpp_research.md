# Research: sources/llvm-project/clang/test/SemaCXX/nullability.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/nullability.cpp`
Main C++ nullability test covering raw pointers, member pointers, `_Nullable` class types, templates, smart-pointer-like classes, conversions, conditional expressions, lambdas with array parameters, and completeness checks. Important symbols are `AddNonNull`, `SmartPtr`, `accepts_nonnull_*`, conversion functions, and `Template<int*>`; it integrates nullability parsing, template instantiation, argument checking, and nullable-to-nonnull conversion warnings. Risks are high because class nullability, aliases, and dependent types all exercise rarely used corners.
