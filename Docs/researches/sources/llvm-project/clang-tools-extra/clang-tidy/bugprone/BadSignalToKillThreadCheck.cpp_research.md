# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/BadSignalToKillThreadCheck.cpp

Purpose
- Implements `bugprone-bad-signal-to-kill-thread`, warning when `pthread_kill` is used with the numeric value of `SIGTERM`.
- Targets the bug pattern of terminating a thread with a process-termination signal.

Important APIs/data structures
- Registers a `callExpr` matcher for `::pthread_kill` with exactly two arguments and an integer literal second argument.
- Uses a translation-unit static `Preprocessor *PP` and per-check `SigtermValue` cache.
- Uses `Preprocessor::macros()`, `MacroInfo`, token spelling, and `llvm::APInt` to resolve the active `SIGTERM` macro value.

Control flow
- `registerMatchers()` binds candidate `pthread_kill` calls as `thread-kill` and the signal literal as `integer-literal`.
- `registerPPCallbacks()` stores the current preprocessor pointer for macro inspection.
- `check()` lazily expands `SIGTERM` to an unsigned value; if the call literal equals that value, it emits a diagnostic at the call begin location.

Dependencies
- Depends on Clang AST matchers and preprocessor APIs.
- Uses `<optional>` for the cached macro value.

Integration points
- Registered in `BugproneTidyModule.cpp` as `bugprone-bad-signal-to-kill-thread` and compiled into `clangTidyBugproneModule`.
- Interacts with target/platform headers because `SIGTERM` is discovered from macro definitions, not hard-coded.

Risks
- The file-level static `PP` is shared across check instances, which is fragile if check objects or preprocessors overlap.
- Only literal second arguments are matched; named constants, enum values, or macro-expanded literals may need separate handling depending on AST form.
- Macro expansion assumes the last token is a literal integer; expression-like macro definitions are ignored.

Test/build signals
- Tests need platform-controlled `SIGTERM` macro definitions, positive literal matches, non-SIGTERM literals, missing/non-literal `SIGTERM`, and `pthread_kill` calls with non-literal signal expressions.
