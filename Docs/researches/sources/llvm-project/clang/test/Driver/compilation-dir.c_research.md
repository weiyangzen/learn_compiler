# Research: sources/llvm-project/clang/test/Driver/compilation-dir.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/compilation-dir.c`
- Purpose: validates `-fdebug-compilation-dir`/`-ffile-compilation-dir` lowering and default working-directory capture.
- Important config: explicit checks for `"-fdebug-compilation-dir=."` and implicit current directory from `%S`; also covers integrated assembler mode.
- Integration role: debug metadata path policy test for both compiler and assembler frontends.
- Risk/study note: path-sensitive; good reference for aliasing `-ffile-compilation-dir` to debug-compilation-dir behavior.
