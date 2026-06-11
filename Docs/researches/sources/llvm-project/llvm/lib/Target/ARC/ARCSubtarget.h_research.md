# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCSubtarget.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCSubtarget.h`
Declares the ARC subtarget object and accessors for instruction info, frame lowering, target lowering, register info, and DAG target info.

Important symbols:
- Owns `InstrInfo`, `FrameLowering`, `TLInfo`, and `TSInfo`.
- Feature bit visible in this subset is `Xnorm`, surfaced by `hasNorm()`.

Integration role:
- The subtarget is the canonical object passed into most ARC backend constructors.
- TableGen-generated subtarget feature plumbing attaches here.

Study note:
- `getRegisterInfo()` delegates through `InstrInfo.getRegisterInfo()` rather than owning a separate register-info object.
