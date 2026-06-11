# Research: sources/llvm-project/clang/test/Headers/system_reserved_names.h

Source group: `group-005826-46b55f8ebd64`
Grouped report: `Docs/researches/groups/group-005826-46b55f8ebd64_research.md`

## `sources/llvm-project/clang/test/Headers/system_reserved_names.h`
Purpose: namespace-poisoning helper header used to catch accidental macro collisions in system/standard-library headers. Important symbols/config: defines a large set of reserved-style names (`_A`, `__input`, `__unused`, etc.), user-legal template-ish names (`A`, `Args`, `Type`, etc.), Windows-style `min/max`, curses names, and ctype macros, with platform-specific exclusions. Dependencies: none beyond preprocessor context. Integration role: stress harness for header hygiene, especially push/pop correctness and reserved-name avoidance. Risks/study: platform guards are part of the contract; changing them changes which collisions are exercised.
