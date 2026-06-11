# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFRegisterInfo.h

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFRegisterInfo.h`
Declares the BPF register-info overrides used by frame elimination and calling-convention machinery. The key APIs are callee-saved mask queries, reserved register computation, frame-index elimination, and frame-register selection. This header is small but important because it defines the backend’s view of which architectural registers are usable versus fixed. It pairs directly with the TableGen register description and the `.cpp` frame-offset rewriting logic.
