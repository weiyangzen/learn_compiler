# Research: sources/linux/arch/sparc/kernel/tsb.S

## Purpose
This file implements SPARC64 TSB and TLB miss handling, trap-time page-table walks, TSB insertion/flush, context-switch programming, and TSB initialization/copy routines.

## Important APIs/Data Structures
- Trap entry labels: `tsb_miss_dtlb`, `tsb_miss_itlb`, `tsb_do_fault`, and `sparc64_realfault_common`.
- Runtime service routines: `__tsb_insert`, `tsb_flush`, `__tsb_context_switch`, `copy_tsb`, `tsb_init`, and `NGtsb_init`.
- Uses per-CPU trap-block fields like `TRAP_PER_CPU_PGD_PADDR`, `TRAP_PER_CPU_TSB_HUGE`, and temporary huge-TSB storage.

## Control Flow
- DTLB/ITLB miss entry reads the faulting virtual address and branches into `tsb_miss_page_table_walk`.
- The trap path optionally probes huge-page TSB state before walking page tables.
- On a valid PTE, `tsb_reload` locks and writes the TSB entry, then reloads either DTLB or ITLB.
- sun4v patch sections rewrite some instruction sequences so the miss path branches into hypervisor-specific TLB load code rather than raw ASI loads.
- Fault paths unwind into `tsb_do_fault`, which routes to common fault handling and the window-fixup trampoline when necessary.
- Non-trap helpers manage bulk TSB operations for process setup and context switching.

## Dependencies
- Heavy use of macros and constants from `asm/tsb.h`, `asm/hypervisor.h`, `asm/mmu.h`, and trap-block definitions.
- Depends on page-table-walk macros and external C handlers like `hugetlb_setup()` and the generic fault entry path.
- Linker patch sections in `vmlinux.lds.S` must exist for `.sun4v_*` and TSB patch records.

## Integration Points
- `ttable_64.S` vectors ITLB/DTLB misses into this code.
- `traps_64.c` supplies the real fault handlers used when TSB refill cannot complete.
- Process/MMU code uses `__tsb_context_switch`, `__tsb_insert`, and initialization helpers during address-space management.

## Risks
- Trap-level code runs with very little safety margin; register conventions and patch-site semantics must stay exact.
- Huge-page setup during a trap is subtle and depends on temporary trap-stack state plus hypervisor patching.
- Any mismatch between software PTE interpretation and TLB write format risks silent address-translation corruption.

## Test/Build Signals
- Presence of `.sun4v_1insn_patch` and `.sun4v_2insn_patch` records ties this file to post-link patching support.
- The code exports named assembly entrypoints used by MMU code and trap tables, so missing symbols fail at link time.
- The logic is architecture- and configuration-sensitive, especially with `CONFIG_HUGETLB_PAGE` and transparent huge pages enabled.

