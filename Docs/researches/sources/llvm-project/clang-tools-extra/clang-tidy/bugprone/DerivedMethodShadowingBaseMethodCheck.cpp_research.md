# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/DerivedMethodShadowingBaseMethodCheck.cpp

Purpose
- Implements `bugprone-derived-method-shadowing-base-method`, warning when a derived method shadows a similar base method instead of overriding.

Important APIs/data structures
- Helpers compare parameter basic canonical unqualified non-reference types and method names/constness; custom matcher searches accessible non-std base classes recursively and binds `base_method`.

Control flow
- Matcher targets non-static, non-private, non-implicit, non-constructor, non-override, non-template in-class methods in derived classes; `check()` reports the shadowing method and notes the base method.

Dependencies
- Depends on ASTMatchers and CXX base/method APIs.

Integration points
- Registered as `bugprone-derived-method-shadowing-base-method`; C++-only and spelled-source traversal.

Risks
- Ignores private bases and std namespace bases; templates/out-of-line definitions are skipped; parameter comparison strips references/qualifiers which may be intentionally broad.

Test/build signals
- Tests should cover same name/signature, const mismatch, private bases, std bases, multiple inheritance, templates, out-of-line definitions, overrides, static methods, and notes.
