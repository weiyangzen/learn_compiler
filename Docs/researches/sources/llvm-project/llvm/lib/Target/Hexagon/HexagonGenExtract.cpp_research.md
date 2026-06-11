# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenExtract.cpp

Source group: `group-006507-b908386f7cf7`
Grouped report: `Docs/researches/groups/group-006507-b908386f7cf7_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGenExtract.cpp`
- Purpose: IR-level `FunctionPass` that recognizes shift/and idioms and replaces them with Hexagon `extractu` intrinsics (`hexagon_S2_extractu` / `hexagon_S2_extractup`).
- Important symbols/configuration:
  - `ExtractCutoff` limits how many replacements occur.
  - `NoSR0` avoids generating extracts with source offset 0, because plain logical ops combine better later.
  - `convert` is the core pattern matcher; `visitBlock` walks blocks bottom-up in dominator-tree order.
- Recognized forms: combinations of `lshr`/`ashr`, `shl`, and optional `and` masks over 32- or 64-bit integers. The pass reconstructs width `W`, source offset `SR`, and optional left shift `SL`.
- Dependencies: LLVM IR `PatternMatch`, `IRBuilder`, `DominatorTreeWrapperPass`, and Hexagon intrinsics headers.
- Integration role: canonicalizes bitfield extraction before instruction selection so Hexagon-specific bitfield ops are visible to later lowering rather than relying on generic combine luck.
- Risks:
  - Arithmetic right-shift cases are guarded carefully; masks must eliminate sign-fill bits or conversion is rejected.
  - Only integer widths 32/64 are supported.
  - The pass rewrites uses but leaves old instruction deletion to normal dead-code cleanup.
- Study notes: focus on how `CM`, `M`, `U`, `T`, and `W` are derived; that is the exact legality test for replacing the original bit-manipulation tree.
