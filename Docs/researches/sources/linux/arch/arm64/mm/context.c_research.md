# Research: sources/linux/arch/arm64/mm/context.c

## Purpose
This file implements the ARM64 ASID allocator and address-space context switch machinery for normal MM contexts.

## Important APIs/Data Structures
Core state includes `asid_generation`, `asid_map`, per-CPU `active_asids`, per-CPU `reserved_asids`, `tlb_flush_pending`, and optional `pinned_asid_map`. Public APIs are `verify_cpu_asid_bits()`, `check_and_switch_context()`, `arm64_mm_context_get()`, `arm64_mm_context_put()`, `cpu_do_switch_mm()`, and the init hooks.

## Control Flow
Boot-time init sizes the ASID space, allocates the bitmaps, and computes the limit for pinned ASIDs. On context switch, `check_and_switch_context()` tries a fast per-CPU atomic update, otherwise acquires `cpu_asid_lock`, allocates or rolls the ASID generation with `new_context()`, flushes pending local TLB state if needed, and finally switches TTBRs. Optional pinning lets some mm contexts hold a stable ASID across rollovers.

## Dependencies
It depends on CPU feature probing, MMU context helpers, SMP support, and TLB flush primitives. [`sources/linux/arch/arm64/kvm/vmid.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/kvm/vmid.c) explicitly cites this file as the model for the VMID allocator.

## Integration Points
This file is central to every user-mm context switch on ARM64. It integrates with KPTI, software PAN, CnP, erratum workarounds, and any caller that pins ASIDs through the exported get/put APIs.

## Risks
The biggest risks are generation rollover races, stale TLB use if `tlb_flush_pending` is mishandled, and incorrect pairing between kernel/user ASIDs under KPTI. Because this logic executes on every context switch, even small bugs are catastrophic.

## Test/Build Signals
Signals include boot-time ASID allocator initialization logs, stable context switching under CPU hotplug/mixed-feature systems, and correct behavior of pinned ASID consumers across rollover pressure.
