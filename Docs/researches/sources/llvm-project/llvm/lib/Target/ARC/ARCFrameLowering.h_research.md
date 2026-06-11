# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCFrameLowering.h

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCFrameLowering.h`
Declares ARC’s `TargetFrameLowering` specialization. Public API is the expected LLVM frame-lowering surface: prologue/epilogue emission, callee-save handling, frame-finalization hook, call-frame pseudo elimination, and spill-slot assignment.

Important symbols:
- `ST` caches the owning `ARCSubtarget`.
- `adjustStackToMatchRecords` is private and only declared here; stack growth is down with 4-byte alignment from the constructor.

Integration role:
- Central contract between ARC instruction selection/regalloc and concrete stack-frame layout.
- `hasFPImpl` is the policy point for whether ARC uses `%fp` or pure `%sp` addressing.

Study note:
- Header is thin; most of the ABI policy lives in the `.cpp`.
