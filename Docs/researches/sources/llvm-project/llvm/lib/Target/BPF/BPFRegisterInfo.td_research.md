# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFRegisterInfo.td

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFRegisterInfo.td`
Defines the BPF register file in TableGen: subregister index `sub_32`, 32-bit `W0..W11`, 64-bit `R0..R11`, and the `GPR32`/`GPR` register classes. Each 64-bit register has a single 32-bit low subregister, which explains several later comments about subregister liveness bringing limited value. Register ordering in classes also encodes ABI-relevant special registers like return registers and frame/stack pointers. This file is the authoritative schema for register naming, encoding, and class membership.
