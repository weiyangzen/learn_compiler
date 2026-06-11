# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/zos-mixed-ptr-sizes-sizeof.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/zos-mixed-ptr-sizes-sizeof.c`
- Purpose: record-layout test for structure/union size and padding differences involving `__ptr32` fields on z/OS vs Linux `-fzos-extensions`.
- Important symbols/config: `s1` shows z/OS packing a 4-byte `__ptr32` at offset 12 vs Linux placing it at 16; `s2` is regular 64-bit pointer baseline; packed `s3` and packed unions `u2`/`u3` stress alignment suppression.
- Dependencies/integration: relies on `-fdump-record-layouts`, so it validates frontend AST/ABI layout, not generated code.
- Risks/study notes: the major takeaway is that z/OS gives `__ptr32` genuine 4-byte size/layout effects, while Linux extension mode largely keeps 64-bit layout except where target semantics explicitly differ. Packed unions with mixed pointer sizes are another likely bug source.
