# Research: sources/llvm-project/clang/test/CodeGen/RISCV/ntlh-intrinsics/riscv32-zihintntl.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/ntlh-intrinsics/riscv32-zihintntl.c`
- Purpose: validates RISC-V non-temporal load/store header intrinsics for `riscv32` with `+v +zihintntl`.
- Important symbols/config: includes `<riscv_ntlh.h>` and `<riscv_vector.h>`; `__riscv_ntl_load`/`__riscv_ntl_store` are exercised across scalar, fixed vector, and RVV scalable vector pointer types with domains `INNERMOST_PRIVATE`, `ALL_PRIVATE`, `INNERMOST_SHARED`, and `ALL/default`.
- Dependencies: `FileCheck` matches LLVM IR loads/stores annotated with `!nontemporal` and custom `!riscv-nontemporal-domain` metadata nodes `!6`..`!9`.
- Integration role: checks header API typing, default-argument behavior, metadata emission, alignment preservation, and RVV memory access handling.
- Risks: very exhaustive and repetitive; metadata numbering and exact vector lane forms are sensitive to IR representation changes.
- Study notes: this is a metadata contract test, not instruction-selection coverage; default no-domain argument maps to the `ALL` domain metadata.
