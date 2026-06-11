# Research: sources/llvm-project/clang/test/Preprocessor/predefined-nullability.c

Source group: `group-006028-27ec4e2ae61b`
Grouped report: `Docs/researches/groups/group-006028-27ec4e2ae61b_research.md`

## `sources/llvm-project/clang/test/Preprocessor/predefined-nullability.c`
Purpose: verifies that Clang only predefines Darwin nullability convenience macros on supported Apple targets. The file compares `i386-apple-darwin10` against `x86_64-unknown-linux`.

Important symbols/configuration: Darwin must define `__nonnull`, `__null_unspecified`, and `__nullable` as `_Nonnull`, `_Null_unspecified`, and `_Nullable`. Non-Darwin must not define them, while still defining basic compiler identity like `__clang__`.

Dependencies/integration role: depends on target-conditional predefined macro setup for Objective-C/C-family nullability spellings. It protects a user-visible compatibility surface often consumed by Apple headers.

Risks/study notes: deliberately narrow and easy to read. The key nuance is that absence on non-Darwin is as important as presence on Darwin.
