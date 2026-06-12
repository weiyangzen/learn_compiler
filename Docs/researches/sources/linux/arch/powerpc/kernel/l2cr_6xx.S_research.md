# Research: sources/linux/arch/powerpc/kernel/l2cr_6xx.S

## Purpose
Implements low-level cache-control routines for classic 6xx/74xx PowerPC processors, covering L2 cache, 745x L3 cache, and helper sequences for disabling and re-enabling L1 caches. It exists to wrap processor-specific cache errata and ordering requirements in carefully serialized assembly.

## Important APIs/Data Structures
The callable entry points are `_set_L2CR`, `_get_L2CR`, `_set_L3CR`, `_get_L3CR`, `__flush_disable_L1`, and `__inval_enable_L1`. The file is driven by special-purpose registers like `SPRN_L2CR`, `SPRN_L3CR`, `SPRN_HID0`, and `SPRN_MSSCR0`, plus CPU feature fixup sections keyed by `CPU_FTR_L2CR`, `CPU_FTR_L3CR`, `CPU_FTR_ALTIVEC`, and `CPU_FTR_SPEC7450`.

## Control Flow
`_set_L2CR` first checks CPU feature support, stops data streams, disables interrupts and data relocation, works around HID0 dynamic power management errata, optionally flushes cache contents by touching and `dcbf`-ing a large physical range, disables L2, performs a global invalidation, waits for completion, and finally re-enables the cache if requested. `_set_L3CR` follows the same pattern for 745x L3, including staged `L3RES` and `L3CLKEN` setup and poll loops for invalidation completion. The L1 helpers bulk-touch and flush cache lines before clearing or setting HID0 cache-enable bits.

## Dependencies
Depends on PowerPC processor and cache register definitions, assembler macros, page constants, and runtime feature-fixup sections. The routines assume real low-level execution constraints such as disabled interrupts, controlled MMU state, and processor-family-specific errata workarounds.

## Integration Points
These symbols are consumed by platform or CPU-management code that needs to change cache state during bring-up, power management, or maintenance sequences. They sit below normal kernel abstractions and directly manipulate hardware-visible MSR and SPR state.

## Risks
The routines deliberately disable relocation and interrupts and touch physical memory ranges, so misuse on unsupported CPUs or at the wrong execution point can hang the processor. The error surface includes stale cache contents, incomplete invalidation, and 74xx-family errata around prefetch engines and invalidate state machines.

## Test/Build Signals
Build signals come from CPU feature fixups and whether the kernel still supports the relevant 6xx/74xx families. Runtime validation is mostly hardware-observable: successful cache enable/disable transitions, no hangs in invalidation poll loops, and stable behavior after maintenance operations. Failures usually appear as early hangs, silent data corruption, or cache-related machine instability on affected processors.
