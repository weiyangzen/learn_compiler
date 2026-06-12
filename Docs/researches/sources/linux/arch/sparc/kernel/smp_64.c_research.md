# Research: sources/linux/arch/sparc/kernel/smp_64.c

## Purpose
This is the main SPARC64 SMP implementation. It handles CPU bring-up, cross-call delivery across multiple processor generations and hypervisor modes, TLB/cache shootdowns, tick synchronization, CPU capture for debugging, reschedule signaling, CPU hotplug teardown, topology map construction, and per-CPU area setup.

## Important APIs/data structures
- Topology masks: `cpu_sibling_map`, `cpu_core_map`, `cpu_core_sib_map`, `cpu_core_sib_cache_map`.
- Boot/online state: `smp_commenced_mask`, `callin_flag`, `cpu_new_thread`.
- Cross-call machinery: `xcall_deliver()`, `smp_cross_call_masked()`, `smp_cross_call()`, `xcall_deliver_impl`.
- Delivery backends: `spitfire_xcall_deliver()`, `cheetah_xcall_deliver()`, `hypervisor_xcall_deliver()`.
- Tick sync: `smp_synchronize_tick_client()`, `smp_synchronize_one_tick()`, `go[]`, `itc_sync_lock`.
- Flush paths: `smp_tsb_sync()`, `smp_flush_dcache_folio_impl()`, `flush_dcache_folio_all()`, `smp_flush_tlb_mm()`, `smp_flush_tlb_pending()`, `smp_flush_tlb_page()`, `smp_flush_tlb_kernel_range()`.
- CPU control: `smp_callin()`, `__cpu_up()`, `arch_smp_send_reschedule()`, `smp_send_stop()`, `cpu_play_dead()`, `__cpu_disable()`, `__cpu_die()`.
- Debug/capture: `smp_capture()`, `smp_release()`, `smp_penguin_jailcell()`, `kgdb_roundup_cpus()`.

## Control flow
- `smp_setup_processor_id()` chooses the cross-call backend from `tlb_type`: Spitfire, Cheetah-family, or hypervisor/Sun4v.
- `__cpu_up()` calls `smp_boot_one_cpu()`, which uses firmware or hypervisor startup (`prom_startcpu*`, `sun4v_cpu_start`) to launch `sparc64_cpu_startup`. After `cpu_online()`, non-hypervisor systems synchronize `%tick` with `smp_synchronize_one_tick()`.
- Secondary CPUs enter `smp_callin()`: install per-CPU offsets, optionally register Sun4v KTSB state, flush TLBs, set up timers, enable caches, attach `init_mm`, notify hotplug notifiers, wait for `smp_commenced_mask`, set themselves online, enable interrupts, and enter the idle loop.
- `xcall_deliver()` disables local IRQs, writes the per-CPU mondo block and CPU target list inside `trap_block`, and invokes the selected delivery backend.
- Spitfire and Cheetah backends perform low-level ASI interrupt dispatch with retry/errata handling; the hypervisor backend uses `sun4v_cpu_mondo_send()` and repacks the remaining target list until progress or timeout.
- Cache/TLB helpers use either xcalls or generic `smp_call_function_many()` to update remote CPUs, while the local CPU performs its own flush after dispatch.
- CPU capture increments a depth counter, broadcasts `xcall_capture`, and traps remote CPUs into `smp_penguin_jailcell()` until `smp_release()` clears `penguins_are_doing_time`.
- Hotplug offlining clears topology membership, reroutes IRQs, marks the CPU offline, and optionally calls `sun4v_cpu_stop()`.

## Dependencies
- Linux SMP, hotplug, MM, folio, and percpu allocators.
- SPARC64 trap block, hypervisor, PROM, Starfire, TLB, and timer infrastructure.
- Assembly-side xcall handlers referenced by symbols such as `xcall_flush_tlb_mm`, `xcall_call_function`, and `xcall_receive_signal`.

## Integration points
- Closely integrated with `trampoline_64.S`, `sun4v_ivec.S`, timer code in `time_64.c`, and MMU/trap data structures in `trap_block`.
- Exports topology masks used by scheduler topology and cache-domain logic.
- Hooks generic SMP IPI entry points into xcalls and Sun4v CPU poke support.
- Per-CPU allocation setup uses OF or machine-description CPU data discovery, tying SMP bring-up to firmware topology.

## Risks
- Cross-call delivery is architecture-fragile: errata workarounds, busy/NACK retry loops, and hypervisor timeouts can panic the machine on stalls.
- Several paths assume interrupts are fully disabled while manipulating per-CPU mondo buffers; reentrancy bugs would corrupt remote-call state.
- CPU hotplug behavior differs sharply between PROM and hypervisor environments; partial teardown can leave topology maps or IRQ routing stale.
- The file contains low-level processor-specific assumptions (`tlb_type`, Starfire UPA remapping, Sun4v API versions) that are hard to validate outside target hardware.
- There is an apparent source typo in the local `__local_flush_dcache_folio()` path: `unsigned long pfn = folio_pfn(folio)` is missing a semicolon in the extracted source, which would be a direct build failure unless the tree differs elsewhere.

## Test/build signals
- Build-time signals include heavy dependence on SPARC64-only headers, optional `CONFIG_SUN_LDOMS`, `CONFIG_HOTPLUG_CPU`, `CONFIG_KGDB`, and aliasing-related options.
- Runtime signals are strong: CPUs must transition into `cpu_online_mask`, call-function IPIs must execute, TLB flushes must propagate, and scheduler reschedules must work both via xcall and CPU poke.
- Diagnostic output includes stuck processor notices, tick synchronization logs, mondo timeout/error reports, and CPU stop failure messages.
