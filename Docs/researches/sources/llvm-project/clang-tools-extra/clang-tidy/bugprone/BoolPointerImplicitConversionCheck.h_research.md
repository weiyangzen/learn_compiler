# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/BoolPointerImplicitConversionCheck.h

Purpose
- Declares the clang-tidy check class for dubious implicit conversion from `bool *` to `bool` in conditions.

Important APIs/data structures
- Defines `BoolPointerImplicitConversionCheck : ClangTidyCheck`.
- Overrides `registerMatchers()` and `check()`.

Control flow
- Constructor delegates directly to `ClangTidyCheck`; implementation handles all matching and diagnostics.

Dependencies
- Includes `../ClangTidyCheck.h`.

Integration points
- Included by module registration and paired with the `.cpp` implementation.

Risks
- Minimal interface; behavior changes such as configurability or language gating would require header changes.

Test/build signals
- Build compiles via the bugprone module; behavior is exercised by clang-tidy diagnostic/fix-it tests.
