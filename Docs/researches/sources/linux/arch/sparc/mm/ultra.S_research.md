# Research: sources/linux/arch/sparc/mm/ultra.S

## Purpose
Holds the SPARC64 low-level TLB and D-cache maintenance routines for Spitfire, Cheetah, and hypervisor-backed systems, plus SMP cross-call assembly and runtime patching support.

## Important APIs/Data Structures
- Base flush entry points: `__flush_tlb_mm()`, `__flush_tlb_page()`, `__flush_tlb_pending()`, `__flush_tlb_kernel_range()`, `__flush_icache_page()`, and optional `__flush_dcache_page()`.
- Runtime patch and SMP helpers: `tlb_patch_one()`, `cheetah_patch_cachetlbops()`, `hypervisor_patch_cachetlbops()`, `xcall_flush_tlb_*`, `xcall_sync_tick()`, `xcall_call_function*()`, and snapshot capture routines.

## Control Flow
- The default code paths implement Spitfire semantics, while alternate Cheetah and hypervisor implementations live in the same file.
- Boot-time patchers copy the relevant instruction sequences over the generic entry points to specialize the running kernel for the detected MMU environment.
- SMP cross-call handlers run at trap level with interrupts disabled and perform remote TLB or cache work before `retry` returns to the trap machinery.

## Dependencies
- Depends on MMU ASIs, hypervisor trap numbers, CPU-data layout, trap tables, and cache-flush contracts defined elsewhere in the SPARC64 arch code.

## Integration Points
- This file is the assembly substrate for SPARC64 TLB flush APIs used by higher-level MM code and SMP infrastructure.

## Risks
- It combines trap-level assembly, runtime self-patching, and hypervisor error fallbacks; a small register or instruction-count mistake can break all address-space invalidation on a platform class.
- The patched instruction counts in `cheetah_patch_cachetlbops()` and `hypervisor_patch_cachetlbops()` must stay synchronized with the replacement sequences.

## Test/Build Signals
- Build success depends on the assembler accepting all trap-level and hypervisor sequences.
- Runtime signals include correct remote TLB shootdowns, successful CPU snapshot xcalls, and absence of hypervisor TLB error traps during normal MM activity.
