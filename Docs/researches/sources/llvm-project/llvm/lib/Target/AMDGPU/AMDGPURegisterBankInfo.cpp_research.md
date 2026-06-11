# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegisterBankInfo.cpp

Source group: `group-006442-65380daba33f`
Grouped report: `Docs/researches/groups/group-006442-65380daba33f_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegisterBankInfo.cpp`
- Purpose: target-specific `RegisterBankInfo` implementation for AMDGPU GlobalISel. It decides legal/preferred bank mappings across `SGPR`, `VGPR`, `AGPR`, and pseudo-bank `VCC`, and rewrites generic MIR when simple bank assignment is insufficient.
- Important symbols:
  - `ApplyRegBankMapping`: `GISelChangeObserver` that tags newly created legalization registers with banks and rewrites problematic boolean extensions from `VCC` into `select` form.
  - `copyCost`, `getBreakDownCost`, `getRegBankFromRegClass`: core cost/legality helpers. They encode “VGPR/AGPR/VCC -> SGPR is generally illegal”, boolean special cases, and AGPR copy quirks.
  - `getInstrAlternativeMappings*`: provides scored alternative bank layouts for loads, boolean ops, `select`, carry ops, and selected intrinsics like `readlane`, `writelane`, `s_buffer_load`, `sendmsg`, DS ordered ops.
  - `executeInWaterfallLoop`, `collectWaterfallOperands`, `buildReadFirstLane`, `constrainOpWithReadfirstlane`: the key machinery for legalizing operands that architecturally must be scalar but may be divergent. This builds CFG-level “waterfall loops” and uses `V_READFIRSTLANE_B32`.
  - `applyMappingLoad`, `applyMappingSBufferLoad`, `applyMappingImage`, `applyMappingBFE`, `applyMappingMAD_64_32`, `applyMappingSMULU64`, `applyMappingDynStackAlloc`: targeted post-mapping repairs/lowerings.
  - `applyMappingImpl`: the main rewrite dispatcher after a bank mapping is chosen.
  - `getInstrMapping`: the main “fast mode must be legal” mapping function; it contains a very large opcode/intrinsic switch and often deliberately “lies” that SGPR-only operands are legal so `applyMappingImpl` can repair them later.
- Dependencies/configuration:
  - Strongly tied to `GCNSubtarget`, `SIRegisterInfo`, `SIInstrInfo`, `SIMachineFunctionInfo`, `LegalizerHelper`, `MachineIRBuilder`, `AMDGPUGlobalISelUtils`, `AMDGPULaneMaskUtils`, and generated bank defs from `AMDGPUGenRegisterBank.inc/.def`.
  - Many decisions are subtarget-gated: scalar subword loads, wave32/64 behavior, scalar float support, SMRD/MUBUF availability, AGPR/MFMA support, `gfx12`/`gfx1250` cases.
- Integration role:
  - Sits in the GlobalISel pipeline between generic MIR and instruction selection.
  - Encodes AMDGPU’s non-orthogonal bank rules: scalar vs vector execution, boolean/VCC representation, constant-bus simplifications, scalar-load eligibility, and divergent resource/index handling for buffers/images/intrinsics.
  - It is not just a selector; it actively restructures MIR, widens/narrows types, inserts copies/selects, and may split blocks to build loop-based legalization.
- Risks:
  - Very high complexity and switch-heavy maintenance burden; behavior is distributed across `getInstrMapping`, alternative mappings, and `applyMappingImpl`.
  - Boolean handling is fragile: `s1` means different things depending on context, and multiple comments note artifact exceptions and `FIXME`s.
  - Several paths intentionally accept illegal-looking mappings and rely on later repair; bugs here can surface only in GlobalISel fast mode or obscure intrinsic lowering.
  - Waterfall-loop generation mutates CFG and operand users in place; off-by-one/insertion-point mistakes here would be hard to diagnose.
  - Numerous `TODO`/`FIXME`/`HACK` markers indicate unfinished TableGen coverage, imperfect cost modeling, and special cases around 96/128-bit loads, scalar booleans, and intrinsic operand modeling.
- Study notes:
  - Read in this order: top-of-file comments, `copyCost`/`getInstrAlternativeMappings`, `executeInWaterfallLoop`, `applyMappingImpl`, then `getInstrMapping`.
  - The central mental model is: prefer trivially legal VGPR mappings, preserve SGPR when truly uniform, represent vector booleans in `VCC`, and repair SGPR-only operands with `readfirstlane` or waterfall loops.
