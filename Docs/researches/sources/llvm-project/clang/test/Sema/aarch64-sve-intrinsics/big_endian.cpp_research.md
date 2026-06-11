# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/big_endian.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/big_endian.cpp`
- Purpose: ensures including `<arm_sve.h>` on big-endian AArch64 is rejected.
- Key symbols/config: `RUN` uses `-triple aarch64_be-none-linux-gnu`; file-level expected error says big endian is unsupported.
- Integration role: header guard/regression test for unsupported ABI mode.
- Risks/study notes: this is a policy test, not a semantic intrinsic test.
