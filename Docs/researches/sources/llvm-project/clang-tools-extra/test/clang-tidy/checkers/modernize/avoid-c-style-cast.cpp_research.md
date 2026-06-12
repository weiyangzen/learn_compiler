# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/avoid-c-style-cast.cpp

## Purpose
This is the main C++ regression test for `modernize-avoid-c-style-cast`. It verifies warnings and fix-its for redundant casts, `static_cast`, `const_cast`, `reinterpret_cast`, ambiguous casts, templates, extern-C code, macros, enum special cases, and overloaded function casts.

## Important APIs/Data Structures
- `%check_clang_tidy -std=c++11-or-later ... -- -fexceptions` drives the test.
- Fixture types include `Enum`, `X`, `Y`, typedefs for pointer and function types, and templates `TemplateStruct` and `A`.
- `CHECK-MESSAGES` validates diagnostic kind selection; `CHECK-FIXES` validates rewritten C++ casts or removal of redundant casts.
- Function pointer/reference typedefs (`FnPtrVoid`, `FnRefVoid`, `FnRefInt`) stress overloaded function disambiguation.

## Control Flow
The file walks from scalar and pointer casts to references, nested casts, enum casts, templates, extern-C scopes, macros, and overloaded function casts. The check must classify each C-style cast by semantic effect, then either rewrite it to a named cast, remove it when redundant, or leave the source unchanged when the safe replacement is ambiguous.

## Dependencies
The test depends on C++11-or-later parsing, clang-tidy's fix-it application, and exception-enabled compilation. It uses only local fixture declarations rather than standard headers.

## Integration Points
This test connects the check to AST cast classification, typedef spelling preservation, overload resolution, template instantiation diagnostics, macro avoidance, and language-linkage scopes. It also tests that AST artifacts from enum non-type template arguments do not cause false positives.

## Risks
Important risks include choosing `static_cast` where `const_cast` is required, changing ambiguous casts, breaking overloaded-function disambiguation syntax, or emitting duplicate warnings for template instantiations. Formatting around parentheses and whitespace is also covered and can regress fix-it output.

## Test/Build Signals
The RUN line uses `%check_clang_tidy -std=c++11-or-later` with `modernize-avoid-c-style-cast`. Passing requires every expected warning and fix-it to match, while intentionally ambiguous cases keep the original C-style cast.
