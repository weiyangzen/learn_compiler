# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-sdata-module-flag.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-sdata-module-flag.c`
- Purpose: checks `SmallDataLimit` module flag emission for ELF RISC-V targets under `-G`, `-msmall-data-limit`, `-msmall-data-threshold`, and PIC.
- Important symbols/config: `test()` is trivial; RUN lines cover RV32/RV64 combinations and confirm no `+small-data-limit=` target feature is emitted.
- Dependencies: driver-style `%clang` invocations for ELF triples.
- Integration role: ensures small-data policy is carried as module metadata instead of target-features, matching downstream codegen expectations.
- Risks: driver option precedence is encoded here, especially that `-G4` dominates over `-msmall-data-limit=2` in the combined case.
- Study notes: PIC disables small-data by forcing limit `0`.
