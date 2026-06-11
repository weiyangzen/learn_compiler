# Research: sources/llvm-project/llvm/lib/Target/ARM/ARM.h

Source group: `group-006471-1cb104625987`
Grouped report: `Docs/researches/groups/group-006471-1cb104625987_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARM.h`
Purpose: top-level public header for the LLVM ARM backend inside `lib/Target/ARM`. It exposes pass factory functions, pass-registration hooks, MC lowering entry points, and two new-pass-manager load/store optimization pass wrappers.

Important symbols/configuration:
- Pass factories such as `createARMISelDag`, `createARMConstantIslandPass`, `createThumb2ITBlockPass`, `createARMSLSHardeningPass`, `createARMIndirectThunks`, `createMVELaneInterleavingPass`.
- Registration hooks `initialize*Pass(PassRegistry &)`, which bind legacy passes into LLVM’s pass registry.
- `LowerARMMachineInstrToMCInst(...)`, the key bridge from `MachineInstr` to `MCInst` used by assembly/object emission.
- `ARMPreAllocLoadStoreOptPass` and `ARMLoadStoreOptPass` use `OptionalPassInfoMixin` and expose `run(MachineFunction &, MachineFunctionAnalysisManager &)`, indicating new-PM machine-function integration.

Dependencies:
- LLVM codegen/pass infrastructure: `MachineFunctionAnalysisManager`, `LegacyPassManager`, `CodeGenOptLevel`.
- ARM-specific forward declarations: `ARMAsmPrinter`, `ARMBaseTargetMachine`, `ARMRegisterBankInfo`, `ARMSubtarget`.
- Standard library dependency on `std::function` for `createThumb2SizeReductionPass`.

Integration role:
- Central declaration point tying together instruction selection, machine optimizations, hardening, MVE/Thumb transforms, and asm emission.
- Shows coexistence of legacy `FunctionPass` APIs and newer `Pass`/`OptionalPassInfoMixin` machine passes.

Risks:
- Large pass surface means registration or pipeline-order mistakes can silently affect codegen.
- Mixed legacy/new-PM APIs make ownership and pipeline composition easier to get wrong.
- `createThumb2SizeReductionPass` taking an optional callback means behavior can be externally policy-driven.

Study notes:
- Use this file as an index for ARM backend phases.
- Group passes by purpose: ISel, pseudo expansion, layout/islands, Thumb/MVE transforms, security hardening, load/store opts.
