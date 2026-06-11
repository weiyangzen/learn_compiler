# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFMIChecking.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFMIChecking.cpp`
Implements a pre-emit legality check pass focused on atomic `XADD{W,D}` result usage. `hasLiveDefs` works around disabled subregister liveness by correlating live 32-bit defs with implicit dead 64-bit superreg defs, then `processAtomicInsts` diagnoses illegal use of XADD return values on older subtargets. The pass is deliberately narrow and only runs for CPU versions lacking newer semantics (`getHasJmp32()` short-circuits it). Main risk is subtle dependence on LLVM’s implicit-def conventions for subregisters; if MI formation changes, this legality check could become inaccurate.
