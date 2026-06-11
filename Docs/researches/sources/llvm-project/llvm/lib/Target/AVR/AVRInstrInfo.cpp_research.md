# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRInstrInfo.cpp

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRInstrInfo.cpp`
- Purpose: AVR `TargetInstrInfo` implementation for register copies, stack slot loads/stores, branch analysis/insertion/removal, instruction sizing, and branch relaxation support.
- Important symbols: `copyPhysReg`, `storeRegToStackSlot`, `loadRegFromStackSlot`, `analyzeBranch`, `insertBranch`, `removeBranch`, `reverseBranchCondition`, `getInstSizeInBytes`, `insertIndirectBranch`, plus condition helpers `getBrCond`, `getCondFromBranchOpc`, `getOppositeCondition`.
- Integration role: this is the post-isel machine instruction policy layer. It decides how virtual/machine-level operations become concrete instruction sequences, especially around branches and frame slot traffic. `AVRTargetLowering` custom inserters rely on descriptors/policies exposed here.
- Dependencies: uses `AVRMachineFunctionInfo` to mark spills, `AVRRegisterInfo` for register splitting/legality, `AVRSubtarget` features like `hasMOVW()` and `hasJMPCALL()`, and generated opcode metadata from `AVRGenInstrInfo.inc`.
- Risks: branch analysis is intentionally conservative and only handles a subset of branch patterns. The `LDDWRdYQ` workaround for PR13375 indicates known register allocator/early-clobber fragility. `insertIndirectBranch` is misnamed and may still emit `RJMP` even when out of range if hardware lacks `JMP`, deferring failure to the linker.
- Study notes: read `copyPhysReg` and branch functions first; they show practical AVR constraints like paired-register copies, fallthrough branch rewrites, and fixed-size instruction accounting.
