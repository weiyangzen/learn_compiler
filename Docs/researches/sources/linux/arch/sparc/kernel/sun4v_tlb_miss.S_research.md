# Research: sources/linux/arch/sparc/kernel/sun4v_tlb_miss.S

## Purpose
This file implements Sun4v TLB miss, protection-fault, access-exception, unaligned-access, and selected privileged-action trap handlers. It performs fast-path TSB lookups and hypervisor TLB loads in assembly, then falls back to generic page-table or fault-reporting paths when necessary.

## Important APIs/data structures
- Main handlers: `sun4v_itlb_miss`, `sun4v_dtlb_miss`, `sun4v_dtlb_prot`, `sun4v_itsb_miss`, `sun4v_dtsb_miss`.
- Error/fault handlers: `sun4v_itlb_error`, `sun4v_dtlb_error`, `sun4v_bad_ra`, `sun4v_iacc`, `sun4v_iacc_tl1`, `sun4v_dacc`, `sun4v_dacc_tl1`, `sun4v_mna`, `sun4v_privact`, `sun4v_lddfmna`, `sun4v_stdfmna`.
- Patch hook: `sun4v_patch_tlb_handlers`.
- Key macros: `LOAD_ITLB_INFO`, `LOAD_DTLB_INFO`, `COMPUTE_TAG_TARGET`, `COMPUTE_TSB_PTR`, `SUN4V_DO_PATCH`.
- Trap-block state: scratchpad-resident miss info, `TRAP_PER_CPU_PGD_PADDR`, `TRAP_PER_CPU_TSB_HUGE_TEMP`.

## Control flow
- ITLB/DTLB miss handlers fetch fault address/context from hypervisor scratchpad state, locate the user TSB pointer, compute the TSB tag target, load the candidate tag/PTE, and compare tags.
- On a tag hit they invoke `HV_MMU_MAP_ADDR_TRAP` with the vaddr, context, PTE, and IMMU/DMMU selector; success returns with `retry`.
- On a miss they branch into the page-table-walk fastpath (`tsb_miss_page_table_walk*`), with optional hugepage TSB support by stashing the secondary TSB pointer.
- `sun4v_dtlb_prot` converts a DTLB protection fault into the generic real-fault path, handling TL>1 spill/fill cases specially through `winfix_trampoline`.
- Access-error handlers capture detailed fault state and escalate into C reporting routines via trap wrappers.
- The access-exception, unaligned, privileged-action, and floating unaligned handlers package the hypervisor-provided fault metadata and dispatch into C helpers.
- `sun4v_patch_tlb_handlers` rewrites generic trap-table branch slots to point at these Sun4v handlers at runtime.

## Dependencies
- Hypervisor MMU fast-trap interfaces and fault-info layout.
- Generic page-table-walk/fault handlers such as `sparc64_realfault_common`, `tsb_miss_page_table_walk`, and the various C report helpers.
- Runtime trap-table patching support and text I-cache flush behavior.

## Integration points
- Central to Sun4v virtual memory performance: it is the hot path for TLB refill.
- Connected to trap setup code that calls `sun4v_patch_tlb_handlers`.
- Hands off to C code only for slow paths, detailed logging, or user-visible fault handling.

## Risks
- Extremely performance-sensitive and architecture-specific; tiny mistakes in tag computation, scratchpad offsets, or patching would crash or silently corrupt address translation.
- Fast-path code assumes hypervisor scratchpad state is current and coherent for the active CPU/trap level.
- Runtime instruction patching must preserve branch encoding and flush semantics exactly.

## Test/build signals
- Build signals include successful assembly and availability of referenced fallback symbols.
- Runtime validation comes from stable VM behavior on Sun4v: TLB refills, fault reporting, hugepage handling, and access-exception delivery.
- Patch function execution is a major bring-up signal because trap-table redirection depends on it.
