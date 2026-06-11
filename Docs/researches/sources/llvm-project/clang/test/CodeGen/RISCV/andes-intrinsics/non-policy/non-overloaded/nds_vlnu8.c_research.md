# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vlnu8.c

Source group: `group-005176-c918c49016d9`
Grouped report: `Docs/researches/groups/group-005176-c918c49016d9_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vlnu8.c`
Purpose: unsigned counterpart to `nds_vln8.c`, covering `__riscv_nds_vlnu8_v_*` and masked forms. Important symbols/config: same target feature setup and pointer input, but CHECKs use `@llvm.riscv.nds.vlnu.*` / `.mask` and return `vuint8*` families. Dependencies/integration: exercises overload-free builtin names for unsigned special loads from `<andes_vector.h>`. Risks/study notes: useful comparison against the signed file for spotting whether signedness only changes the C types and intrinsic basename, while mask/policy plumbing remains identical.
