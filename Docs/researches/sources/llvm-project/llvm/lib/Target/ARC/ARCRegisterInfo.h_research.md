# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCRegisterInfo.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCRegisterInfo.h`
Declares ARC register-info overrides. Standard responsibilities are callee-saved lists, reserved registers, scavenging policy, frame-index elimination, call-preserved mask, and frame-register queries.

Important symbol:
- `needsFrameMoves` is a static helper returning `MF.needsFrameMoves()`.

Integration role:
- Consumed by regalloc, frame lowering, PEI, and debug/CFI emission.
- Header is narrow; all offset/addressing policy lives in the `.cpp`.
