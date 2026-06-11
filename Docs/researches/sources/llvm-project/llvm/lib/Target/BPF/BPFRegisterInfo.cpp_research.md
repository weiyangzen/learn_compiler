# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFRegisterInfo.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFRegisterInfo.cpp`
Implements BPF register semantics, especially callee-saved masks, reserved registers, and frame-index elimination. `R10/W10` are reserved as read-only frame pointer and `R11/W11` as pseudo stack pointer; `getCallPreservedMask` special-cases `CallingConv::PreserveAll`. `eliminateFrameIndex` rewrites frame references either into direct base+offset forms or expands pseudo `FI_ri` / `MOV_rr` frame-address cases into `MOV_rr` + `ADD_ri`, while `WarnSize` emits a diagnostic if stack offsets exceed the configurable `-bpf-stack-size` limit. The main integration point is PEI/frame lowering, and the main risk is that stack-limit enforcement is warning-style and offset-based, not a structural proof of safety.
