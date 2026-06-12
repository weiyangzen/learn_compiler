# Research: sources/linux/arch/sparc/kernel/trampoline_64.S

## Purpose
This file is the SPARC64 secondary-CPU bootstrap trampoline. It detects processor/hypervisor class, enables core MMU/cache facilities, locks kernel TLB mappings through PROM or hypervisor interfaces, installs per-CPU trap state, switches from temporary bootstrap state to the real thread stack and `%g6` current-thread pointer, and then enters `smp_callin()`.

## Important APIs/data structures
- Main entry range: `sparc64_cpu_startup` to `sparc64_cpu_startup_end`.
- Major labels: `cheetah_plus_startup`, `cheetah_startup`, `cheetah_generic_startup`, `niagara_startup`, `spitfire_startup`, `startup_continue`, `niagara_lock_tlb`, `after_lock_tlb`.
- Embedded PROM strings/buffers: `call_method`, `itlb_load`, `dtlb_load`, `tramp_stack`.
- External state: `prom_entry_lock`, `kern_locked_tte_data`, `num_kernel_image_mappings`, `trap_block`, `sparc64_ttable_tl0`, `sparc64_kern_pri_context`, `cpu_new_thread` cookie, `init_thread_union`.

## Control flow
- Entry branches according to CPU class: Sun4v/Niagara, Cheetah-family, or Spitfire. Each path performs class-specific cache/MMU/timer-disable initialization.
- Non-Sun4v systems take a PROM-mediated path that acquires `prom_entry_lock`, switches to a temporary locked stack, and repeatedly calls the PROM `SUNW,itlb-load`/`SUNW,dtlb-load` methods to lock kernel 4 MB mappings.
- Sun4v/Niagara systems instead issue `HV_FAST_MMU_MAP_PERM_ADDR` hypervisor traps for each permanent mapping.
- After TLB locking, the trampoline zeroes primary/secondary contexts, switches to a temporary stack, initializes irqwork and trap state, optionally registers Sun4v mondo queues, and installs the real trap table through PROM.
- Finally it loads the real `thread_info` pointer from the cookie, derives `current` and the final stack pointer, enables interrupts, and calls `smp_callin()`. Return is considered fatal and loops through `cpu_panic()`.

## Dependencies
- Processor-class detection macros and many SPARC64 low-level register definitions.
- PROM client-interface buffer (`p1275buf`) and trap-table update support.
- Common SMP code in `smp_64.c`, hypervisor queue registration, and trap-block initialization.

## Integration points
- `smp_boot_one_cpu()` passes this entry address to firmware/hypervisor along with a pointer to `cpu_new_thread`.
- Closely coupled with `time_64.c` and `smp_64.c` because timer setup, trap-block registration, and final CPU online state happen immediately afterward.
- Sun4v-specific one-instruction patch sections indicate later runtime patching for ASI differences.

## Risks
- This is one of the most hardware-sensitive paths in the architecture: PROM locking, TLB locking, temporary stack placement, and trap-table handoff must all succeed before normal kernel assumptions hold.
- It intentionally avoids `%g4/%g5/%g6` until the real trap/current-thread state is established; accidental early use would be catastrophic.
- Class-specific startup forks mean regression risk differs by CPU generation and hypervisor mode.

## Test/build signals
- Runtime validation is secondary CPU reachability: successful PROM/hypervisor launch, locked kernel mappings, trap-table handoff, and entry into `smp_callin()`.
- Build signals include correct exported entry symbols and successful assembly of patch sections for Sun4v.
