# Research: sources/llvm-project/clang/test/Preprocessor/deprecate-threads-macro-definition-msvc1939.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/deprecate-threads-macro-definition-msvc1939.c`
Purpose: checks when `__STDC_NO_THREADS__` stops being defined for newer MSVC compatibility versions in C11. Important symbols/configuration: `-fms-compatibility-version=19.33/19.39/19.40`, `-std=c89/c99/c11`, `arm64ec-windows-msvc`. Dependencies: MSVC-version-specific standard library capability model. Integration role: keeps Clang’s emulation of MSVC thread-support macros aligned with toolset evolution. Risks: version thresholds must track Microsoft behavior precisely. Study notes: only C11 loses the macro at 19.39+; older C modes still define it.
