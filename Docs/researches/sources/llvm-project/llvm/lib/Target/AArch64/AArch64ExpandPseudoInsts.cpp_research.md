# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64ExpandPseudoInsts.cpp

Source group: `group-006399-49380b6a6859`
Grouped report: `Docs/researches/groups/group-006399-49380b6a6859_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64ExpandPseudoInsts.cpp`

Purpose: large late machine pass that lowers many AArch64 pseudos into real instructions and sometimes new CFG shapes before post-regalloc scheduling.

Important symbols/configuration:
- Main dispatcher: `expandMI`, called from `expandMBB`.
- Core helpers cover distinct families: `expandMOVImm`, `expandCMP_SWAP`, `expandCMP_SWAP_128`, `expand_DestructiveOp`, `expandSVEBitwisePseudo`, `expandSetTagLoop`, `expandSVESpillFill`, `expandCALL_RVMARKER`, `expandCALL_BTI`, `expandStoreSwiftAsyncContext`, `expandRestoreZASave`, `expandCommitZASave`, `expandCondSMToggle`, `expandMultiVecPseudo`, `expandFormTuplePseudo`.
- `transferImpOps` preserves pseudo implicit uses/defs across expansion.
- Many expansions create/modify CFG and recompute live-ins with `LivePhysRegs`.

Dependencies/integration:
- Heavily depends on `AArch64InstrInfo`, `AArch64Subtarget`, `AArch64MachineFunctionInfo`, `AArch64ExpandImm`, addressing mode helpers, and machine CFG utilities.
- Runs after register allocation; some expansions assume physical regs, live-in recalculation, or final calling convention details.
- Supports both legacy and new PM.

Risks:
- This file mixes simple opcode substitutions with complex control-flow synthesis; regressions here can affect scheduling, liveness, unwind/call metadata, and ABI details.
- Many cases are highly target/ABI specific: Mach-O block addresses, arm64e pointer authentication, SME/ZA state toggling, tagged memory ops.
- Iterator invalidation is managed manually via `NextMBBI`; CFG-splitting cases must reset traversal carefully.

Study notes:
- Immediate/address pseudo lowering delegates to `AArch64ExpandImm`, while other pseudos are expanded inline with explicit `BuildMI`.
- Conditional pseudo expansion uses `splitAt` to isolate the pseudo into its own block, then inserts new branches/calls around it.
- This file is a key late-lowering hub for SVE/SME, atomics, calls, TLS, tagged memory, and tuple/vector pseudos.
