# Research: sources/llvm-project/clang/test/CIR/CodeGen/dlti_be.c

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/dlti_be.c`
Big-endian counterpart of the DLTI layout test for `aarch64_be-linux-gnu`. The key study point is that some integer entries carry different ABI/preferred alignment vectors and the module endianness flips to `"big"`; risk is target-registration and backend-layout drift.
