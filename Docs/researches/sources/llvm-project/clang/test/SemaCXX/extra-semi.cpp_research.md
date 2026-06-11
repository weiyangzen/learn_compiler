# Research: sources/llvm-project/clang/test/SemaCXX/extra-semi.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/extra-semi.cpp`
Purpose: verifies warnings for extra top-level semicolons across dialects and warning groups. Symbols/config: RUN lines cover C++98 through C++2a, `-Wextra-semi`, `-Weverything`, and re-enabling `-Wc++98-compat-extra-semi`; tests a free function, namespace/class declarations, and an out-of-line method definition. Dependencies/integration: uses `__cplusplus`-conditioned expected text to ensure dialect-specific wording stays correct. Risks/study: useful for tracking warning-group plumbing, especially compatibility warnings that invert meaning between pre-C++11 and later modes.
