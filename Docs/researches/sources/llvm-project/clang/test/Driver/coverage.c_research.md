# Research: sources/llvm-project/clang/test/Driver/coverage.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/coverage.c`
- Purpose: validates compile-time coverage file naming and enabling conditions.
- Important config: `-ftest-coverage`, `-fprofile-arcs`, `--coverage`, `-fprofile-dir`, `-dumpdir`, relative/absolute `-o`, and Linux `PWD=/proc/self/cwd` behavior.
- Integration role: ensures `.gcno`/`.gcda` path derivation is stable in single- and multi-source link-style driver invocations.
- Risks/study notes: path synthesis is subtle; this file is the best visible reference for how output basename, `-dumpdir`, and `PWD` affect GCC-compat coverage file locations.
