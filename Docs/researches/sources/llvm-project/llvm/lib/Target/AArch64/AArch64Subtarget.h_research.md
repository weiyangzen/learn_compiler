# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64Subtarget.h

Source group: `group-006420-0d068497feda`
Grouped report: `Docs/researches/groups/group-006420-0d068497feda_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64Subtarget.h`
Purpose: declaration of the `AArch64Subtarget` object, which is the main per-subtarget/per-function query surface for AArch64 backend code.

Important symbols/configuration:
- `ARMProcFamilyEnum` and the generated feature booleans define hardware capability state.
- Stores tuning/state fields such as cache/prefetch parameters, loop/function alignment, jump-table limits, register reservation bitvectors, streaming/SVE bounds, `VScaleForTuning`, `DefaultSVETFOpts`, `EnableSubregLiveness`.
- Exposes GlobalISel components via `getCallLowering()`, `getInlineAsmLowering()`, `getInstructionSelector()`, `getLegalizerInfo()`, `getRegBankInfo()`.
- Rich query API covers streaming/SVE availability, vectorization eligibility, register reservations, TBI, OS/binformat predicates, AA usage, global-reference classification, scheduling policy, pointer-auth checks, Swift async frame behavior, and tail-folding defaults.

Dependencies/integration:
- Includes major AArch64 backend interfaces: frame lowering, lowering, instr info, pointer auth, register info, selection DAG info.
- Used throughout AArch64 codegen as the authoritative source for feature/tuning/ABI decisions.

Risks:
- Some helpers encode conservative policy rather than raw capability, e.g. `getMinVectorRegisterBitWidth()` can return 0 and effectively disable vectorization in streaming-unsafe contexts.
- The override `classifyGlobalFunctionReference(const GlobalValue *)` is a compatibility stub returning 0; callers need the overload taking `TargetMachine`.
- Register reservation state is split across “reserved always” and “reserved for RA”, which matters when interpreting availability.

Study notes:
- The header is dense but useful as an index of all AArch64 backend decision points.
- Many later passes query these methods instead of checking features directly; understanding those helpers is more important than memorizing fields.
