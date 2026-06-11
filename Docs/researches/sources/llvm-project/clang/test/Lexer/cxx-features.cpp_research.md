# Research: sources/llvm-project/clang/test/Lexer/cxx-features.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cxx-features.cpp`
Purpose: massive feature-test macro conformance matrix for SD-6 style `__cpp_*` macros across C++98 through C++2c and several flag combinations. Important symbols/config: macro `check(...)` selects the expected value per language mode; the file then asserts values for dozens of features, including coroutine, modules, char8_t, constexpr, concepts, exceptions, RTTI, and more. Dependencies/integration: tightly coupled to Clang’s language-mode feature tables and flag-driven feature suppression. Risks/study notes: this is a central inventory file; changes here often reflect intentional language-mode policy updates rather than bugs.
