# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/CommandProcessorCheck.cpp

Purpose
- Implements `bugprone-command-processor`, warning on calls that invoke a shell command processor.

Important APIs/data structures
- Matcher targets `::system`, `::popen`, and `::_popen`, binding callee as `func` and call as `expr`; excludes `system(nullptr)`.

Control flow
- `registerMatchers()` builds the call filter; `check()` reports that calling the function uses a command processor.

Dependencies
- Depends on ASTMatchers and function declaration identity/name matching.

Integration points
- Registered as `bugprone-command-processor`; no language gate in the header.

Risks
- Name matching is simple and global; wrappers or namespace aliases are not covered, and `system(0)` exclusion depends on null-pointer-constant matching.

Test/build signals
- Tests should cover `system`, `popen`, `_popen`, `system(nullptr)`, `system(0)`, aliases/wrappers, and C/C++ modes.
