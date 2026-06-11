# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-atomics.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-atomics.c`
- Purpose: verifies diagnostics about lock-free atomic size limits on RISC-V with and without the `A` extension.
- Important symbols/config: `test_i8_atomics`, `test_i32_atomics`, `test_i64_atomics` call `__c11_atomic_load/store/fetch_add`; RUN lines use `-verify` prefixes `no-atomics`, `small-atomics`, `all-atomics`.
- Dependencies: `<stdatomic.h>`, `<stdint.h>`; no IR checks, only frontend warnings.
- Integration role: ties target feature detection to max lock-free size computation: none without `+a`, 4-byte lock-free on RV32 with `+a`, full 8-byte on RV64 with `+a`.
- Risks: diagnostic wording is part of the contract here; warning text changes will break the test.
- Study notes: concise example of how Clang models target atomics purely from ISA/XLEN, not source type intent.
