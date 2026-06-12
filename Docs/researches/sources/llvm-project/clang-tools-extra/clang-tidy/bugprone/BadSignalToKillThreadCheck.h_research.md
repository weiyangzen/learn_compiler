# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/BadSignalToKillThreadCheck.h

Purpose
- Declares the check class for finding `pthread_kill` calls that raise `SIGTERM`.

Important APIs/data structures
- Defines `BadSignalToKillThreadCheck : ClangTidyCheck`.
- Overrides `registerMatchers()`, `check()`, and `registerPPCallbacks()`.
- Stores `std::optional<unsigned> SigtermValue` for lazy macro-value caching.

Control flow
- The check participates in both matcher and preprocessor callback phases.
- Constructor is trivial; all state is initialized on demand in implementation.

Dependencies
- Includes `../ClangTidyCheck.h` and `<optional>`.
- Requires Clang preprocessor types via method signature inherited from tidy.

Integration points
- Included by the bugprone module registration file.
- Paired with implementation that uses `SigtermValue` to avoid repeated macro parsing.

Risks
- Any future option for signal names or functions would require constructor/storeOptions changes.
- Cached value is per check object, while the preprocessor pointer is implementation-global.

Test/build signals
- Header is build-validated by compiling the module and any test that runs the check with PP callbacks enabled.
