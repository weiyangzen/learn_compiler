# Research: sources/llvm-project/llvm/lib/Target/ARM/ThumbRegisterInfo.cpp

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ThumbRegisterInfo.cpp`
Purpose: Thumb register-info implementation, mostly Thumb1-specific frame-index elimination and immediate materialization support, with shared constant-pool loaders for Thumb1/Thumb2.

Important symbols/configuration:
- `ThumbRegisterInfo` tracks `IsThumb1Only`.
- Register-class policy: `getLargestLegalSuperClass`, `getPointerRegClass`.
- Constant materialization helpers: `emitThumb1LoadConstPool`, `emitThumb2LoadConstPool`, `emitLoadConstPool`.
- Address materialization helpers: `emitThumbRegPlusImmInReg`, `emitThumbRegPlusImmediate`.
- Frame-index logic: `rewriteFrameIndex`, `resolveFrameIndex`, `eliminateFrameIndex`, `useFPForScavengingIndex`.

Dependencies:
- Uses `ARMBaseRegisterInfo`, `ARMSubtarget`, frame lowering, constant pools, scavenging, and machine function/frame metadata.

Integration role:
- Supplies the Thumb-specific register/legalization machinery that frame lowering and generic PEI rely on.
- For Thumb1 especially, it rewrites frame-index references into legal low-register/SP-relative forms or synthesizes address-computation sequences.

Risks:
- Thumb1 frame-index elimination is highly encoding-sensitive: high-register bases, execute-only mode, scavenging slots, predicate stripping/reinsertion, and large offsets all interact.
- Incorrect offset splitting or opcode conversion (`tLDRspi` -> `tLDRi`, etc.) would break stack access correctness.

Study notes:
- This file is where many Thumb1 “can’t encode that directly” issues are resolved.
- The distinction between `emitThumbRegPlusImmInReg` and `emitThumbRegPlusImmediate` is useful: one materializes via register, the other prefers short add/sub sequences first.
