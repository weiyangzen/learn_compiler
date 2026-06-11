# Research: sources/llvm-project/clang/test/CIR/CodeGen/bitfields.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/bitfields.cpp`
- Purpose: C++ counterpart of basic bitfield read/write coverage, with mangled names and chained assignment behavior.
- Important symbols/config: `S`, `T`, `def`, `load_field`, `store_field`, `store_bitfield_to_bitfield`; same `!rec_S`, `#bfi_c` style checks as C version.
- Dependencies/integration: ensures CIR C++ frontend feeds the same bitfield machinery as C, while preserving C++ ABI/mangling.
- Risks/study notes: smaller than `bitfields.c`; useful to isolate C++-specific path differences, especially assignment return values in `s->a = s->b = 3`.
