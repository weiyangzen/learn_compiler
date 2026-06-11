# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIFrameLowering.cpp

Source group: `group-006455-5acb5dcbe9e0`
Grouped report: `Docs/researches/groups/group-006455-5acb5dcbe9e0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFrameLowering.cpp`
Purpose: AMDGPU frame lowering and prologue/epilogue construction for both entry functions and callable functions, covering scratch setup, flat scratch init, SGPR/VGPR/AGPR spill strategy, WWM handling, callee-save slot assignment, emergency scavenging slots, and final stack-pointer/frame-pointer materialization.

Important symbols/configuration:
- Hidden flag `amdgpu-spill-vgpr-to-agpr` gates VGPR-to-AGPR spill optimization.
- Utility routines:
  - Register search: `findUnusedRegister`, `findScratchNonCalleeSaveRegister`.
  - SGPR spill planning: `getVGPRSpillLaneOrTempRegister`.
  - Scratch memory ops: `buildPrologSpill`, `buildEpilogRestore`.
  - PAL GIT pointer synthesis: `buildGitPtr`.
  - EXEC save helper for WWM spills: `buildScratchExecCopy`.
- `PrologEpilogSGPRSpillBuilder`: encapsulates SGPR save/restore via memory, VGPR lane, or scratch SGPR copy.
- Entry-function setup:
  - `emitEntryFunctionPrologue`
  - `emitEntryFunctionFlatScratchInit`
  - `emitEntryFunctionScratchRsrcRegSetup`
  - `getEntryFunctionReservedScratchRsrcReg`
- Callable-function setup:
  - `emitPrologue`, `emitEpilogue`
  - `emitCSRSpillStores`, `emitCSRSpillRestores`
- Frame/RA preparation:
  - `processFunctionBeforeFrameFinalized`
  - `processFunctionBeforeFrameIndicesReplaced`
  - `determinePrologEpilogSGPRSaves`
  - `determineCalleeSaves`, `determineCalleeSavesSGPR`
  - `assignCalleeSavedSpillSlots` and block-op specialization via `assignSlotsUsingVGPRBlocks`
  - `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`
  - `allocateScavengingFrameIndexesNearIncomingSP`, `eliminateCallFramePseudoInstr`
  - stack-pointer/frame-pointer predicates `hasFPImpl`, `requiresStackPointerReference`, `mayReserveScratchForCWSR`

Dependencies:
- Deep coupling to `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `SIMachineFunctionInfo`, `MachineFrameInfo`, `LiveRegUnits`, `RegScavenger`, stack object APIs, and AMDGPU-specific pseudos/opcodes/hardware registers (`FLAT_SCR`, `M0`, SRDs, block spill ops, WWM returns).
- Uses target calling convention data, preloaded SGPR bookkeeping, denser register-class APIs, and stack ID semantics (`Default`, `NoAlloc`, `SGPRSpill`).

Integration role:
- Central backend phase translating abstract frame/callee-save decisions into AMDGPU-specific machine instructions and reserved-register policies.
- Also cleans up earlier spill planning by converting dead SGPR/VGPR spill objects, opportunistically relocating reserved AGPR/VGPR/SGPR helpers after RA, and wiring live-ins needed by special spill paths.
- Connects function ABI setup (scratch descriptor, flat scratch, MODE replay bit) with low-level RA/spill infrastructure.

Risks:
- Control flow is highly architecture- and ABI-dependent: PAL vs HSA/Mesa, flat scratch enabled/architected, GFX9/GFX10+, GFX90A vs gfx908, wave32 vs wave64, chain/whole-wave/entry/callable functions.
- Many paths rely on finding unused physical registers; failure is fatal in several helpers.
- Stack/spill correctness depends on delayed planning across multiple phases (`determine*`, `processFunctionBeforeFrameFinalized`, `emitPrologue/Epilogue`); subtle ordering bugs could break live-ins, reserved regs, or frame index elimination.
- The code contains explicit FIXME/TODO areas around scratch setup timing, frame-pointer prediction, block allocation heuristics, spill-to-AGPR interactions, and offset-range handling.

Study notes:
- Split reading into three themes: entry-function scratch initialization, callable-function prologue/epilogue emission, and pre-finalization spill/register planning.
- `SIMachineFunctionInfo` is the main state carrier; many emitted behaviors are driven by flags and precomputed spill records stored there.
- WWM handling is a separate complexity layer: EXEC manipulation, inactive-lane saves, and special return pseudos.
- `assignSlotsUsingVGPRBlocks` and `spill/restoreCalleeSavedRegisters` show how backend-specific block spill ops compress CSR traffic.
