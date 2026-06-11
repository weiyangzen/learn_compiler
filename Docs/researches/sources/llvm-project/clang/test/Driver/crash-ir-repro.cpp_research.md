# Research: sources/llvm-project/clang/test/Driver/crash-ir-repro.cpp

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/crash-ir-repro.cpp`
- Purpose: tests crash reproducer generation when crashing while working with an existing `.ll` output path.
- Important config: first emits `%t.ll`, then recompiles with `-DCRASH` to trigger `#pragma clang __debug parser_crash`; checks both source and `.sh` repro mention.
- Integration role: regression around IR-related crash reproduction paths.
- Risks/study notes: explicitly unsupported under UBSan/HWASan due signal behavior differences, so sanitizer interaction is part of test context.
