# Research: sources/llvm-project/clang/test/Driver/save-temps.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/save-temps.c`
Purpose: validates `-save-temps`/`-save-temps=cwd|obj` job construction, temp file naming, multi-arch suffixing, and a few assembler/debug-info corner cases. Important outputs are `.i`, `.bc`, `.s`, `.o`, lipo aggregation for fat binaries, and CMSE feature forwarding to `cc1as`; dependencies are `%clang`, Apple multi-arch driver behavior, and `FileCheck`. Risk: strongly tied to job graph ordering and temp-name conventions, so pipeline simplifications can break it.
