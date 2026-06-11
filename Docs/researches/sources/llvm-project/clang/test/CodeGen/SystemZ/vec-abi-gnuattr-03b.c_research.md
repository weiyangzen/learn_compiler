# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-03b.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-03b.c`
- Purpose: positive test that narrow vectors (8-byte `v2i32`) still count as visible vector ABI exposure.
- Important symbols/config: external `bar(v2i32)`; `foo()` constructs and passes a narrow vector; expects module flag emission.
- Dependencies/integration: complements wide-vector tests by proving the trigger is vector-typed interface visibility, not just 16-byte vector width.
- Risks/study notes: easy place for implementation bugs if the detector special-cases only standard zVector widths.
