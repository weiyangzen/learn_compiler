# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/FloatLoopCounterCheck.cpp

Purpose
- Implements `bugprone-float-loop-counter`, warning on floating-point loop counters in `for` statements.

Important APIs/data structures
- Matcher targets `forStmt` loop init/increment/condition patterns involving floating scalar variables.

Control flow
- `registerMatchers()` binds suspicious loops; `check()` diagnoses the loop/counter location.

Dependencies
- Depends on ASTMatchers and type classification APIs.

Integration points
- Registered as `bugprone-float-loop-counter`.

Risks
- Floating loop patterns vary widely; matcher may miss complex increments or warn on intentional numerical loops.

Test/build signals
- Tests should cover float/double counters, integer counters, multiple init variables, compound increments, templates, and macros.
