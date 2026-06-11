# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCRegisterInfo.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCRegisterInfo.cpp`
Implements register-reservation policy, callee-save mask access, frame-index elimination, scavenging requirements, and frame-register choice.

Important behavior:
- Reserves `ILINK`, `SP`, `GP`, `R25`, `BLINK`, and `FP`.
- Requires scavenging and prefers FP-based scavenging indices.
- `eliminateFrameIndex` computes final offsets relative to `%sp` or `%fp`, then calls `replaceFrameIndex`.
- `replaceFrameIndex` rewrites `LD/ST/GETFI` frame-index pseudos into concrete addressing, using `LD_rlimm` for far loads or scavenged scratch regs plus `ADD` for other far references.

Dependencies:
- Assumes stack layout decisions from `ARCFrameLowering`.
- Uses `ARCInstrInfo` opcodes and `RegScavenger`.

Risks / study notes:
- Far store/frame references require scratch-register materialization; this path is more complex than far loads.
- Offset bound assertions distinguish positive stack objects vs negative fixed objects depending on FP usage.
