# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CopyConstructorInitCheck.h

Purpose
- Declares the C++ copy-constructor base-initialization check.

Important APIs/data structures
- Class overrides C++ language support plus matcher/check methods.

Control flow
- Trivial constructor; implementation performs matching and fix-its.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included by module registration.

Risks
- No options; future policy choices would require public fields/options.

Test/build signals
- Build plus fix-it tests validate it.
