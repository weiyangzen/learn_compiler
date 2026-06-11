# Research: sources/llvm-project/clang/test/Driver/crash-report-multi-arch.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/crash-report-multi-arch.c`
- Purpose: verifies Darwin multi-arch crash reproduction captures only the crashing arch, or the first crashing arch.
- Important config: `-arch arm64 -arch arm64e -arch x86_64`, `CLANG_CRASH_DIAGNOSTICS_DIR`, macro-controlled `#pragma clang __debug crash`, and script checks for the selected `-triple`.
- Integration role: multi-arch driver crash isolation policy test.
- Risks/study notes: key study point is that repro scripts strip other `-arch` flags and target only the selected failing architecture.
