# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonFrameLowering.cpp

Source group: `group-006507-b908386f7cf7`
Grouped report: `Docs/researches/groups/group-006507-b908386f7cf7_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonFrameLowering.cpp`
- Purpose: main Hexagon frame-lowering implementation for PEI-stage work: frame creation/destruction, callee-saved spill/restore, CFI emission, shrink-wrapping, stack-object addressing, spill macro expansion, and spill-slot optimization.
- Key ABI model: long file comment defines SP/FP/AP roles. The aligned pointer `AP` exists only for the hard case `var-sized allocas + extra alignment`; `PS_aligna`, `PS_fia`, and `PS_alloca` are the central pseudo-ops this file materializes.
- Important configuration: many hidden `cl::opt`s steer behavior, notably `disable-hexagon-dealloc-ret`, `enable-stackovf-sanitizer`, `hexagon-shrink-frame`, `hexagon-fp-elim`, spill-function thresholds, spill-slot optimization, and save/restore long-call selection.
- Main integration points:
  - `HexagonCallFrameInformation` pass injects CFI when `MF.needsFrameMoves()`.
  - `emitPrologue` centralizes both prologue and epilogue placement so shrink-wrapping can move them away from entry/returns.
  - `hasFPImpl` and `getFrameIndexReference` decide SP/FP/AP-based addressing and expose the target’s stack model to generic LLVM frame logic.
- Important symbols/algorithms:
  - `findShrunkPrologEpilog` uses dominator/post-dominator trees and rejects loops.
  - `insertPrologueInBlock`/`insertEpilogueInBlock` handle musl varargs, `allocframe`, stack realignment, tail-call-aware restore/dealloc cases, and optional stack overflow checks.
  - `assignCalleeSavedSpillSlots` canonicalizes CSR sets across sub/super-registers, honoring reserved regs and AP.
  - `expandSpillMacros` lowers pseudo stack ops for predicate/modifier/HVX registers; `optimizeSpillSlots` tries to replace stack traffic with a physical register over a live range.
- Dependencies: `HexagonInstrInfo`, `HexagonRegisterInfo`, `HexagonMachineFunctionInfo`, `HexagonBlockRanges`, `MachineDominatorTree`, `MachinePostDominatorTree`, `LivePhysRegs`, `RegScavenger`, and Hexagon-specific opcodes/register classes.
- Risks:
  - Many special paths depend on ABI/subtarget state (`musl`, PIC, long calls, varargs, noreturn-stack-elim); correctness is spread across several helpers.
  - Spill-slot optimization is deliberately conservative but still assumes simple base+imm stack accesses and non-atomic/non-volatile memops.
  - CFI/SP/FP/AP offset math is subtle, especially around functions without `allocframe` and around formal-argument offsets already biased by `HexagonISelLowering`.
- Study notes: trace `determineCalleeSaves -> assignCalleeSavedSpillSlots -> emitPrologue -> insertCSRSpillsInBlock/insertPrologueInBlock -> insertCFIInstructions`. For AP behavior, read `needsAligna`, `processFunctionBeforeFrameFinalized`, and `getFrameIndexReference` together.
