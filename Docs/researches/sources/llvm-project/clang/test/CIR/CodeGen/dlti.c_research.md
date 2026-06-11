# Research: sources/llvm-project/clang/test/CIR/CodeGen/dlti.c

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/dlti.c`
Validates DLTI data layout emission for little-endian x86_64 CIR modules. The important configuration is the `#dlti.dl_spec` payload for integer widths, pointer address spaces, float widths, stack alignment, and `"little"` endianness; breakage here would affect many downstream layout-dependent tests.
