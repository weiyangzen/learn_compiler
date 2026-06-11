# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMFrameLowering.cpp

Source group: `group-006476-809e6f2f746f`
Grouped report: `Docs/researches/groups/group-006476-809e6f2f746f_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMFrameLowering.cpp`
Purpose: implements ARM `TargetFrameLowering` behavior for prologue/epilogue emission, callee-save spill layout, frame-index resolution, emergency spill strategy, unwind metadata, and segmented-stack prologue rewriting. The file is the concrete policy layer between generic LLVM frame lowering / PEI and ARM-specific ABI, encoding, and OS unwind requirements.

Important symbols/configuration:
- `SpillAlignedNEONRegs` (`align-neon-spills`): enables a special aligned spill path for contiguous `d8+` NEON callee-saves on subtargets with only 4-byte SP alignment guarantees.
- `SpillArea` and `getSpillArea(...)`: central classification of each saved register into stack subregions (`GPRCS1/2/3`, `DPRCS1/2`, `FPStatus`, `FPCXT`) based on subtarget split mode and aligned NEON spill count.
- `needsWinCFI`, `insertSEH`, `insertSEHRange`: synthesize Windows SEH unwind pseudo-ops by pattern-matching the exact machine instructions emitted in prologue/epilogue.
- `StackAdjustingInsts`: tracks stack-adjusting instructions so DWARF CFA offsets can be emitted in the right order, especially before FP takes over CFA definition.
- `emitAligningInstructions`, `emitAlignedDPRCS2Spills`, `emitAlignedDPRCS2Restores`, `skipAlignedDPRCS2Spills`: stack realignment and special NEON spill/reload sequences.
- `WindowsRequiresStackProbe`: gates `__chkstk` probing using `stack-probe-size` / `no-stack-arg-probe`.
- `determineCalleeSaves`, `assignCalleeSavedSpillSlots`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`: decide what must be saved, how extra scavenging capacity is created, and how spill code is emitted.
- `adjustForSegmentedStacks`: rewrites CFG around the function prologue to insert split-stack checks and `__morestack` call protocol.
- `alignToARMConstant`: helper for constants representable by ARM immediate encoding, used by segmented-stack lowering.

Dependencies:
- ARM backend types: `ARMSubtarget`, `ARMBaseInstrInfo`, `ARMBaseRegisterInfo`, `ARMFunctionInfo`, ARM addressing/base info, register classes and opcodes.
- Generic codegen APIs: `MachineFunction`, `MachineFrameInfo`, `MachineBasicBlock`, `CFIInstBuilder`, `RegScavenger`, PEI-facing callee-save info, target options.
- IR/ABI state: function attributes such as `NoReturn`, `NoUnwind`, `interrupt`, `save-fp`, `naked`, split-stack state, PAC/CMSE-related target features.

Integration role:
- Drives final stack layout used by PEI and frame-index elimination.
- Encodes ABI differences across ARM/Thumb/Thumb2, Windows SEH, ELF DWARF CFI, AAPCS frame records, CMSE secure entry, PAC return-address signing, and segmented stacks.
- Supplies offsets recorded into `ARMFunctionInfo`, which later ARM passes/instruction selection rely on for frame references and epilogue restoration.
- Cooperates with register scavenging by proactively forcing extra spills or emergency spill slots when offset ranges are likely to exceed instruction encodings.

Risks:
- Heavy dependence on exact instruction ordering and iterator movement; SEH generation, CFA tracking, and aligned DPRCS2 skipping all assume very specific emitted sequences.
- Many mutually interacting feature branches: Thumb1/Thumb2/ARM, Windows vs ELF, PAC, CMSE, NEON alignment, segmented stacks, stack probing. Small changes can regress unwind correctness or interrupt safety.
- Several conservative estimates (`getMaxFPOffset`, stack-size/scavenging heuristics) are asserted or used to choose spill policy; backend changes elsewhere can invalidate assumptions.
- Uses scratch registers (`R4`, `R5`, `R12`, sometimes FP/LR decisions) in many special paths, so liveness and reserved-register handling are delicate.

Study notes:
- Read in this order: `determineCalleeSaves` -> `spillCalleeSavedRegisters` -> `emitPrologue` -> `ResolveFrameIndexReference` -> `emitEpilogue`.
- Track `PushPopSplitVariation`; it changes not just spill grouping, but FP placement, SEH behavior, and PAC-compatible CSR ordering.
- For unwind behavior, distinguish DWARF CFA emission (`StackAdjustingInsts`, `CFIInstBuilder`) from Windows SEH pseudo-op insertion; they are parallel mechanisms with different assumptions.
- The special aligned NEON path effectively creates a second callee-save region after realignment; offsets and restore behavior are therefore split between normal spill areas and `DPRCS2`.
