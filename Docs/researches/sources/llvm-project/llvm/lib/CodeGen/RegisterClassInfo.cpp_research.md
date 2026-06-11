# Research: sources/llvm-project/llvm/lib/CodeGen/RegisterClassInfo.cpp

Source group: `group-006300-4bfad6f00929`
Grouped report: `Docs/researches/groups/group-006300-4bfad6f00929_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegisterClassInfo.cpp`
- Purpose: computes dynamic per-function register-class allocation order and pressure-set limits, accounting for reserved registers, callee-saved aliases, target cost tables, and allocator direction.
- Important symbols/config: hidden stress knob `stress-regalloc`; `runOnMachineFunction`; `compute`; `computePSetLimit`; state such as `CalleeSavedAliases`, `IgnoreCSRForAllocOrder`, `RegCosts`, `Reserved`, `PSetLimits`, and `Tag`.
- Dependencies: `TargetRegisterInfo`, `TargetSubtargetInfo`, `MachineRegisterInfo`, register pressure set metadata, and target-provided register costs / `ignoreCSRForAllocationOrder` policy.
- Integration role: this is foundational allocator metadata used by greedy and related allocators to build allocation orders and pressure expectations that are valid for the current function’s calling convention and reserved-register set.
- Risks: behavior is intentionally approximate for pressure-set limits (`computePSetLimit` says so directly); cached state must be invalidated whenever target, reverse-order policy, CSR set, ignore-CSR hints, or reserved regs change; `stress-regalloc` can silently clip allocatable registers for testing.
- Study notes: the core policy in `compute` is “volatile/non-CSR regs first, CSR aliases later unless target says to ignore CSR placement,” with `LastCostChange` preserving where cost tiers shift inside the final order.
