# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/BitwisePointerCastCheck.h

Purpose
- Declares the check class for detecting bitwise casts between pointer types.

Important APIs/data structures
- Defines `BitwisePointerCastCheck : ClangTidyCheck`.
- Overrides `registerMatchers()`, `check()`, and `isLanguageVersionSupported()`.

Control flow
- Construction is trivial.
- Language support returns `LangOpts.CPlusPlus`, so C files are excluded.

Dependencies
- Includes only `../ClangTidyCheck.h`.

Integration points
- Included in `BugproneTidyModule.cpp` and implemented by the matching `.cpp` file.

Risks
- No options or traversal override; future configuration would change the public class shape.

Test/build signals
- Compile-time validation comes from the bugprone module build; runtime validation comes from C++ clang-tidy tests.
