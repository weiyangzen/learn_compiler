# Research: sources/llvm-project/clang/test/Driver/crash-diagnostics-dir.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/crash-diagnostics-dir.c`
- Purpose: verifies direct `-fcrash-diagnostics-dir=%t` is honored during an actual compiler crash.
- Important symbols/config: `#pragma clang __debug parser_crash`; diagnostic output must mention generated `.c` reproducer under `%t`.
- Integration role: positive runtime crash-report generation test.
- Risk/study note: practical end-to-end companion to the `-###` propagation tests.
