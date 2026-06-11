# Research: sources/llvm-project/clang/test/CodeGen/RISCV/builtins-riscv-mips.c

Source group: `group-005178-7b7c45cb37b3`
Grouped report: `Docs/researches/groups/group-005178-7b7c45cb37b3_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/builtins-riscv-mips.c`
- Purpose: verifies lowering of RISC-V MIPS-compatibility builtins when `+xmipsexectl` is enabled.
- Important symbols/config: includes `<riscv_mips.h>`; functions call `__mips_pause`, `__mips_ehb`, `__mips_ihb`; `RUN` uses `-target-feature +xmipsexectl`.
- Dependencies/integration: frontend builtin mapping to `llvm.riscv.mips.pause`, `.ehb`, and `.ihb` intrinsics.
- Observed behavior: each wrapper becomes a single tail call to the corresponding LLVM intrinsic.
- Risks/study notes: small but ABI/toolchain-relevant because it proves these compatibility builtins exist only under the feature gate and bypass normal library calls.
