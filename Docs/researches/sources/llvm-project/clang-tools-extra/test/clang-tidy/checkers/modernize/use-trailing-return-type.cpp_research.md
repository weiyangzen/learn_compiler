# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-trailing-return-type.cpp

## Purpose
This is the main regression test for rewriting ordinary function and method declarations to trailing return type syntax.

## Important APIs/Data Structures
The file stubs selected `std` templates and types, then defines free functions, templates, methods, operators, attributes, macros, decltype returns, pointer/reference returns, member pointers, friend declarations, namespaces, name-collision cases, and no-warning samples.

## Control Flow
Sections progress from simple declarations to formatting variants, qualifiers/specifiers, namespace definitions, unsupported return types, complex returns, deduced returns, methods, attributes, templates, macros, and name collisions. Expected fix-its show when the checker can safely move the return type and when it should only warn or leave the text unchanged.

## Dependencies
It runs `%check_clang_tidy` in C++14-or-later mode with `-fdeclspec`, `-fexceptions`, and a command-line macro `COMMAND_LINE_INT=int`.

## Integration Points
The file exercises token-range analysis, declaration-specifier reordering, macro spelling preservation, attribute placement, exception specifiers, ref/cv qualifiers, override/final placement, and collision avoidance with parameter names.

## Risks
Trailing-return rewrites are highly syntax-sensitive. Bad fixes can change storage specifiers, lose attributes, mis-handle macros, create name lookup collisions, or produce invalid function pointer/member pointer syntax.

## Test/Build Signals
`CHECK-MESSAGES` confirms diagnostics; `CHECK-FIXES` distinguishes safe rewrites, unsupported-but-warned cases, and no-op collision cases. Existing trailing return types, constructors, destructors, and conversion operators should remain silent.
