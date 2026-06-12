# Research: sources/linux/arch/powerpc/include/asm/paca.h

## Purpose
Defines the PPC64 PACA, the per-CPU control block that holds hot-path processor state, exception save areas, MMU data, scheduling pointers, idle state, and virtualization bookkeeping.

## Important APIs/data structures
- `register struct paca_struct *local_paca asm("r13")` anchors per-CPU access.
- `get_paca()` and `get_slb_shadow()` are the primary access helpers.
- `struct paca_struct` contains boot constants, exception frames, MMU/TLB state, current task pointers, IRQ masking state, KVM state, idle accounting, and hardware-specific save areas.
- Externs such as `copy_mm_to_paca()`, `paca_ptrs`, `initialise_paca()`, and `allocate_paca()` expose lifecycle management.

## Control flow
Assembly and C code reach per-CPU state through `r13`/`local_paca`. Exception entry/exit, MMU handling, scheduler transitions, and virtualization hooks all read or write fields in `struct paca_struct`.

## Dependencies
Depends on many architecture headers: MMU/page definitions, exception layouts, accounting, cpuidle, HMI/MCE, atomic types, and optional KVM support.

## Integration points
This header is central to PPC64 low-level execution. It is referenced from percpu access, hypervisor call wrappers, paravirt logic, exception code, and MMU handlers.

## Risks
`struct paca_struct` has implicit ABI and cacheline layout constraints, including comments about fields that must remain adjacent or aligned. Reordering or resizing fields can break assembly and hot-path assumptions.

## Test/build signals
Signals include successful PPC64 builds with assembly consumers, SMP boot bringing up PACAs, and runtime exception/scheduler/MMU paths that dereference `local_paca`.
