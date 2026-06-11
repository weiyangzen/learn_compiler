# Research: sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/extract-vector-from-vectors.c

Source group: `group-006042-3f2d166bcae9`
Grouped report: `Docs/researches/groups/group-006042-3f2d166bcae9_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-neon-immediate-ranges/extract-vector-from-vectors.c`
- Purpose: validates the immediate offset argument to `vext*` vector-extract operations.
- Important symbols/config: exercises `vext`/`vextq` for signed, unsigned, float, and polynomial types; legal ranges are `0..lanes-1`.
- Dependencies/integration: depends on `<arm_neon.h>` and tests constant-range checking for byte/halfword/word/dword granularity.
- Risks/study notes: despite similar source shape, valid maxima differ sharply with element width; this catches off-by-one mistakes in wrapper generation.
