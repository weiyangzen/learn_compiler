# Research: sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/riscv.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/riscv.c`
RISC-V invalid CPU and tune-CPU coverage for both `riscv32` and `riscv64`; also verifies tune-only aliases like `generic-ooo`. Role is richer than most CPU-note tests because it checks separate valid-name sets. Risk/study: any tuning-model update changes goldens.
