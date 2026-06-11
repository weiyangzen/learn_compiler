# Research: sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCMCTargetDesc.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/MCTargetDesc/ARCMCTargetDesc.cpp`
Registers ARC MC-layer components: asm info, instruction info, register info, subtarget info, instruction printer, and target streamer.

Important behavior:
- Builds generated MC descriptors via `InitARCMCInstrInfo`, `InitARCMCRegisterInfo`, and `createARCMCSubtargetInfoImpl`.
- `createARCMCAsmInfo` seeds initial CFI state to define CFA as `%sp + 0`.
- `LLVMInitializeARCTargetMC` performs all MC registrations.
- `ARCTargetStreamer` is constructed but carries no extra directives in this subset.

Integration:
- Core bridge from target registration to MC assembly/disassembly/object tooling.
- Includes generated descriptor headers with predicate verifier enabled.

Study note:
- The initial CFA setup must stay aligned with ARC frame-lowering prologue behavior.
