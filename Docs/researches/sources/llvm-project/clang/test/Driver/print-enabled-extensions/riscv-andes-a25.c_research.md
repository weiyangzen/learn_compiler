# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-a25.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-andes-a25.c`
Purpose: validates `--print-enabled-extensions` for `riscv32 -mcpu=andes-a25`. Important symbols are the ordered standard extensions (`i/m/a/f/d/c`, `zicsr`, `zifencei`, `zmmul`, `zaamo`, `zalrsc`, `zca`, `zcd`, `zcf`) plus vendor `xandesperf`, and the synthesized ISA string. Integration role: checks the RISC-V printer emits both human-readable rows and canonical ISA-string serialization. Risk/study note: ordering/version formatting is critical and easy to break.
