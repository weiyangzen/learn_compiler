# Research: sources/llvm-project/clang/test/Preprocessor/line-directive-suppressed.c

Source group: `group-006026-0ed4b7b61728`
Grouped report: `Docs/researches/groups/group-006026-0ed4b7b61728_research.md`

## `sources/llvm-project/clang/test/Preprocessor/line-directive-suppressed.c`
- Purpose: confirms GNU line-marker warnings are emitted for normal C parsing but suppressed for preprocessed input.
- Important configuration: first run parses source normally with `-std=c99 -fsyntax-only -pedantic`; later runs copy to `.i` or force `-x cpp-output` and expect no warnings.
- Integration role / risks / study notes: validates mode-sensitive warning suppression once source is treated as already-preprocessed; useful to understand why `.i` inputs bypass some pedantic diagnostics.
