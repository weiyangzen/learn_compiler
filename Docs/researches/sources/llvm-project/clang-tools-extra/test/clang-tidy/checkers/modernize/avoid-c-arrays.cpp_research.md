# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/avoid-c-arrays.cpp

## Purpose
This lit test validates the `modernize-avoid-c-arrays` clang-tidy check. It covers direct C-style array declarations, variable length arrays, array types written in template arguments and aliases, character arrays, function parameters, explicit instantiations, and suppression inside `extern "C"` regions.

## Important APIs/Data Structures
- `%check_clang_tidy -std=c++17` drives the test and applies `modernize-avoid-c-arrays`.
- Local templates named `array` and `unique_ptr` are test scaffolding, not standard library dependencies.
- Type-trait spellings such as `std::is_same_v`, `std::remove_const_t`, and `std::enable_if_t` stress explicit array type spelling in template parameter defaults.
- `CHECK-MESSAGES` assertions pin diagnostic location and message text, including VLA-specific `std::vector` guidance and parameter guidance that allows `std::array` or `std::vector`.

## Control Flow
The file proceeds through global arrays, local VLA cases, class fields, template arguments, aliases, `extern "C"` suppression, `extern "C++"` re-enablement, and template-heavy explicit array spellings. The relevant flow is compile-time AST traversal: the check must warn where an array type is explicitly written and avoid duplicate or alias-only diagnostics where the concrete array spelling is not present.

## Dependencies
The test includes `<utility>` for type-trait-like names used in the fixture context. It depends on clang-tidy lit helpers, FileCheck-style `CHECK-MESSAGES`, and C++17 parsing. It does not rely on production code from the rest of the repository beyond the clang-tidy test harness.

## Integration Points
This test integrates with the modernize module's array matcher and diagnostic policy. It verifies interaction with language linkage, template instantiation, type aliases, function parameter array syntax, and source-location selection for diagnostics inside templates.

## Risks
The largest regression risk is over-reporting instantiated or aliased array types where no C-style array spelling appears in the source. Other risks include missing arrays nested in type traits, reporting inside `extern "C"`, producing the wrong replacement suggestion for VLAs, and duplicate diagnostics caused by dependent type locations.

## Test/Build Signals
The RUN line is `%check_clang_tidy -std=c++17 %s modernize-avoid-c-arrays %t`. Passing signals require all expected warnings to appear at the annotated lines and no unexpected warnings to break the clang-tidy test harness.
