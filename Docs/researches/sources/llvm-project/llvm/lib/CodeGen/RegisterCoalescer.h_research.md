# Research: sources/llvm-project/llvm/lib/CodeGen/RegisterCoalescer.h

Source group: `group-006301-3222184d5fe9`
Grouped report: `Docs/researches/groups/group-006301-3222184d5fe9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegisterCoalescer.h`
Purpose: small interface/helper header for register coalescing. It defines `CoalescerPair`, the legality/canonicalization helper used by the implementation to reason about a copy and its prospective merged register.

Important symbols/configuration:
- `CoalescerPair` stores `DstReg`, `SrcReg`, `DstIdx`, `SrcIdx`, `Partial`, `CrossClass`, `Flipped`, and `NewRC`.
- `setRegisters(const MachineInstr *)` parses COPY/SUBREG_TO_REG-like moves into a normalized pair, handling virtual/physical asymmetry and computing the merged register class.
- `flip()` swaps source/destination when both are virtual.
- `isCoalescable(const MachineInstr *)` checks whether another move would become an identity copy under the current coalescing mapping.
- Query helpers (`isPhys`, `isPartial`, `isCrossClass`, `isFlipped`, getters) are used throughout `RegisterCoalescer.cpp`.

Dependencies:
- Forward-declares `MachineInstr`, `TargetRegisterClass`, `TargetRegisterInfo`; includes only `MachinePassManager.h` and `Register.h`.
- Depends conceptually on target subregister/class composition rules implemented by `TargetRegisterInfo`.

Integration role:
- Shared normalization layer between raw machine copies and higher-level coalescing logic.
- Encodes the “resulting register” contract that later join/remat/rewrite logic assumes.

Risks:
- The coalescer’s legality depends on `CoalescerPair` normalization being exact; mistakes here cascade into invalid interval joins.
- The asymmetric preference for representing `SrcReg` as the virtual register being removed, and preference for making `SrcReg` a subregister of `DstReg`, leaks into algorithm structure.

Study notes:
- This header is intentionally minimal, but `setRegisters`/`isCoalescable` define the semantic vocabulary used by the `.cpp`.
- When tracing bugs in coalescing decisions, start by checking how a copy is classified here before debugging deeper interval logic.
