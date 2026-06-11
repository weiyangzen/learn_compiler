# Research: sources/llvm-project/clang/test/Driver/mingw-linker-options.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/mingw-linker-options.c`
Purpose: ensures MinGW-only linker-style options (`-mwindows`, `-mconsole`, `-mdll`, `-mthreads`) are merely unused during compilation on GNU Windows targets but rejected on MSVC targets. Integration role: target-gating for driver-level linker aliases. Risk: behavior differs between “unused” and “unsupported,” which matters for compatibility.
