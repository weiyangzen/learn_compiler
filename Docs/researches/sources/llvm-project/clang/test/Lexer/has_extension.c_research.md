# Research: sources/llvm-project/clang/test/Lexer/has_extension.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/has_extension.c`
Purpose: validates `__has_extension` in C, including that it is a superset of `__has_feature` and that some features depend on pedantic mode. Important symbols/config: probes `dummy_extension`, `attribute_overloadable`, `c_static_assert`, `c_generic_selection_with_controlling_type`, `c_alignas`, and double-underscore aliases. Dependencies/integration: PP builtin evaluation tied to language mode and pedantic strictness. Risks/study notes: some “extensions” disappear under `-pedantic-errors`, which this file explicitly encodes.
