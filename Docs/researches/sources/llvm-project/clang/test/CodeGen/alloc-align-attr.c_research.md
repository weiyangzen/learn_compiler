# Research: sources/llvm-project/clang/test/CodeGen/alloc-align-attr.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/alloc-align-attr.c`
Purpose: tests `alloc_align` attribute lowering to post-call `llvm.assume("align")`, especially parameter-index mapping after IR lowering/casting of source-language arguments. Important symbols/config: allocators `m1`-`m4`, `test1`-`test6`, empty and multi-field structs, and widening/truncation/sext/trunc-to-i64 logic; integration is semantic-to-IR mapping for alignment-providing allocation APIs. Risks/study notes: the hard part is matching source parameter numbering to actual IR arguments when aggregates are elided or expanded.
