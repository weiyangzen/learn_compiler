# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetMachine.cpp

Source group: `group-006420-0d068497feda`
Grouped report: `Docs/researches/groups/group-006420-0d068497feda_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetMachine.cpp`
Purpose: defines the AArch64 `TargetMachine`, target registration, subtarget caching, scheduler construction, and most of the AArch64 pass pipeline.

Important symbols/configuration:
- Large set of hidden pipeline knobs: CCMP, branch tuning, copy propagation, machine combiner, store-pair suppression, constant promotion, LOH, dead-def elimination, load/store opt, atomic tidy, early if-conversion, GEP opt, select opt, jump-table compression, loop prefetch, GlobalISel threshold, SME peephole, branch targets, SVE vector min/max, streaming forcing, GISel load/store opts, sink+fold, machine pipeliner, SRLT mitigation.
- `LLVMInitializeAArch64Target()` registers the target machines and all AArch64 passes.
- `getEffectiveRelocModel()` / `getEffectiveAArch64CodeModel()` encode AArch64-specific defaults and restrictions.
- Constructor configures object-file lowering, TLS size bounds, GlobalISel enablement, outliner/debug-entry-value/CFI capabilities.
- `getSubtargetImpl()` builds a cache key from CPU/tune/features/SVE range/streaming/minsize, creates `AArch64Subtarget`, and rejects streaming functions without SME.
- `AArch64PassConfig` wires the pipeline: IR passes, GlobalISel stages, machine SSA opts, ILP opts, pre/post regalloc, pseudo expansion, speculation hardening, pointer auth, branch targets, etc.

Dependencies/integration:
- Central integration point tying together `AArch64Subtarget`, pass registration, GlobalISel, schedulers, object-file lowering, and MIR function info.
- Notably inserts `createAArch64StackTaggingPass()` in IR and `createAArch64StackTaggingPreRALegacyPass()` in machine optimization.

Risks:
- Pipeline behavior is heavily option-dependent; debugging backend differences requires checking these hidden flags.
- GlobalISel enablement logic is subtle and depends on target support, opt level, flags, and code model.
- The subtarget cache key is manual string concatenation; correctness relies on including every property that affects subtarget state.
- Some target defaults are platform-specific hard stops, e.g. Darwin/Windows PIC, Mach-O large-model restrictions, streaming requiring SME.

Study notes:
- This file is the best map of “when does this AArch64 pass run?”
- For stack-tagging and store-pair questions, this file shows exact pipeline placement relative to selection, regalloc, and pseudo expansion.
