# Research: sources/llvm-project/clang/test/Driver/ms-bitfields.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/ms-bitfields.c`
- Purpose: tests `-mms-bitfields` / `-mno-ms-bitfields` mapping to layout-compatibility flags.
- Important configuration: explicit flags should produce `-fms-layout-compatibility=microsoft` or `=itanium`; default targets emit neither explicit mode.
- Dependencies/integration: driver mapping only.
- Risks/study notes: default behavior is target-defined; the test intentionally checks only that no forced compatibility flag is emitted by default.
