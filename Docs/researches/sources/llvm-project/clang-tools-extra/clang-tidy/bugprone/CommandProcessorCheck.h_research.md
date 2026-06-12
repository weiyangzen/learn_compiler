# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CommandProcessorCheck.h

Purpose
- Declares the check for command processor APIs.

Important APIs/data structures
- Defines `CommandProcessorCheck` with matcher and check overrides.

Control flow
- Trivial construction; implementation contains all behavior.

Dependencies
- Depends on `ClangTidyCheck.h`.

Integration points
- Included in the bugprone module.

Risks
- No options or language gating; future configurability requires interface changes.

Test/build signals
- Build and diagnostic tests validate it.
