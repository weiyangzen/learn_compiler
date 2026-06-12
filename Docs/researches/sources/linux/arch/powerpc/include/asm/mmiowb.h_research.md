# Research: sources/linux/arch/powerpc/include/asm/mmiowb.h

## Purpose
Defines the PowerPC-specific MMIO write-barrier state hook and `mmiowb()` implementation when `CONFIG_MMIOWB` is enabled. It then defers to the generic MMIOWB framework for the remaining API.

## Important APIs/Data Structures
The important macros are `arch_mmiowb_state()` and `mmiowb()`. On PowerPC they map the state storage to `local_paca->mmiowb_state` and implement the barrier as a full `mb()`.

## Control Flow
Runtime control flow is minimal. Code that emits ordered MMIO sequences calls `mmiowb()`, which becomes a full barrier when enabled, and the generic framework consults `arch_mmiowb_state()` to maintain per-CPU state.

## Dependencies
Dependencies include compiler/barrier helpers, PACA access, and the generic MMIOWB header. The architecture-specific portion is only active when `CONFIG_MMIOWB` is set.

## Integration Points
Integration points are driver or core synchronization sites that need posted-MMIO ordering on PowerPC, especially on SMP systems where spinlock release alone is insufficient for MMIO ordering semantics.

## Risks
Risk is mostly performance-versus-correctness. Using `mb()` is conservative and safe, but any attempt to weaken it would need a deep understanding of PowerPC MMIO ordering. The PACA-backed state hook also assumes stable per-CPU access at the call sites.

## Test/Build Signals
Build signals are compile coverage with and without `CONFIG_MMIOWB`. Runtime validation should include MMIO ordering tests under lock handoff or interrupt-controller/device register programming paths.
