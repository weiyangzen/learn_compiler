# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.h

Source group: `group-006402-83241d8fe70e`
Grouped report: `Docs/researches/groups/group-006402-83241d8fe70e_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ISelLowering.h`

- Purpose: declaration surface for AArch64 `TargetLowering`, i.e. the backend contract that lowers LLVM IR and legalized DAG/MI operations into AArch64-specific SelectionDAG nodes, custom inserters, calling-convention behavior, atomic expansion choices, vector/SVE handling, and inline-asm constraints.
- Important symbols/configuration:
  - `namespace AArch64::Rounding`, `RoundingBitsPos`, `ReservedFPControlBits`: FPCR rounding-mode and control-bit policy.
  - `getGPRArgRegs()`, `getFPRArgRegs()`: ABI argument register sets.
  - `StackProbeMaxUnprobedStack`, `StackProbeMaxLoopUnroll`: stack-clash probing policy knobs.
  - `namespace ARM64AS { PTR32_SPTR, PTR32_UPTR, PTR64 }`: address-space tags for 32-bit pointer extensions vs normal 64-bit pointers.
  - `AArch64TargetLowering`: the main lowering class; `Subtarget` is the core configuration dependency.
- ABI/data-model behavior visible here:
  - `getPointerTy` is deliberately asymmetric: special pointer address spaces stay `i32`, but normal DAG pointers are always `i64`, even for ILP32, to simplify addressing-mode use.
  - `getVectorIdxWidth` is fixed at 64 bits.
  - Red zone is `128` bytes unless `NoRedZone` is set.
  - Supports Swift error, pointer-auth bundles, KCFI bundles, split CSR for `CXX_FAST_TLS + NoUnwind`.
- Dependencies:
  - Inherits heavily from `TargetLowering`; depends on `SelectionDAG`, `MachineFunction`, `CallingConvLower`, IR instruction/type APIs, and forward-declared `AArch64TargetMachine`/`AArch64Subtarget`.
  - Many declarations imply implementation coupling to AArch64 instruction defs, calling-convention assigners, TLS models, EH lowering, and SVE/SME feature checks elsewhere.
- Integration role:
  - Central dispatch point for target hooks: call/return lowering, legal addressing modes, immediate legality, atomics, varargs, stack guards, tail calls, custom DAG combines, post-isel MI adjustment, custom pseudo expansion, and GlobalISel value tracking.
  - Also bridges ABI-sensitive runtime mechanisms: TLS, exception registers, ptrauth discriminator fixups, inline stack probing, stack protector locations, streaming-mode transitions, and custom inline-asm constraint handling.
- Vector/SVE/SME emphasis:
  - Large amount of interface is dedicated to fixed-length vector lowering onto SVE, predicate handling, reductions, interleaving/deinterleaving, scalable bitcasts, and streaming-mode toggles.
  - Commented `mergeStoresAfterLegalization` override documents a concrete legalization-loop hazard for fixed-length SVE `BUILD_VECTOR`.
- Atomic/memory-model emphasis:
  - Declares IR-expansion policy for atomic loads/stores/RMW/cmpxchg, fence insertion decisions, LL/SC helpers, LSE/LSE128/RCPC suitability, and target MMO flags.
- Risks:
  - This header exposes a very large policy surface; backend behavior is spread across many hooks, so subtle regressions can come from interactions rather than single methods.
  - Pointer-width/address-space rules are easy to misuse: normal pointers are represented as 64-bit in DAG even when source-level models differ.
  - Feature-gated vector and atomic paths imply many subtarget-conditioned behaviors that need implementation-side consistency.
  - Several overrides are profitability heuristics; mis-tuning can cause performance regressions without functional breakage.
- Study notes:
  - Read this interface in clusters: calling convention and ABI, memory/atomics, vector/SVE/SME, inline asm, and pseudo/custom-inserter expansion.
  - The long list of `Lower*` methods is effectively the map of AArch64-specific legalization pressure points.
