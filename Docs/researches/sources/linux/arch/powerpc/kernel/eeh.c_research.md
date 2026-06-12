# Research: sources/linux/arch/powerpc/kernel/eeh.c

## Purpose
Implements the core PowerPC EEH subsystem: enabling/disabling policy, failure detection from MMIO all-ones reads, PE state transitions, log collection, sysfs/debugfs/proc support, passthrough-owner coordination, and exported PE control helpers.

## Important APIs/data structures
- Global policy/state: `eeh_subsystem_flags`, `eeh_max_freezes`, `eeh_debugfs_no_recover`, `eeh_ops`, `confirm_error_lock`, and `struct eeh_stats`.
- Detection and recovery entrypoints: `eeh_dev_check_failure()`, `eeh_check_failure()`, `eeh_pci_enable()`, `eeh_unfreeze_pe()`, `eeh_pe_set_option()`, `eeh_pe_get_state()`, `eeh_pe_reset()`, `eeh_pe_configure()`, and `eeh_pe_inject_err()`.
- Device lifecycle hooks: `eeh_init()`, `eeh_probe_device()`, `eeh_remove_device()`, `eeh_dev_open()`, and `eeh_dev_release()`.
- Logging/debug helpers: `eeh_slot_error_detail()`, `/proc/powerpc/eeh`, and multiple debugfs knobs for forced recovery, device checks, and deliberate MMIO breakage.

## Control flow
- Detection starts when an MMIO accessor sees `0xff...` and calls `eeh_check_failure()`, which uses `eeh_addr_cache_get_dev()` to find the owning `eeh_dev`.
- `eeh_dev_check_failure()` rejects disabled, passed-through, or already-isolated cases, optionally escalates a fenced PHB first, queries platform `eeh_ops->get_state()`, marks the relevant PE isolated, and queues an async recovery event.
- Recovery helpers such as `eeh_pci_enable()`, `eeh_unfreeze_pe()`, and `eeh_pe_reset()` wrap platform `eeh_ops` while enforcing wait-state polling and PE state bookkeeping.
- Device probe/removal paths attach `eeh_dev` state, cache BAR ranges, create sysfs entries, and maintain the PE tree.
- Pass-through open/release logic increments `pass_dev_cnt` and may proactively unfreeze or reset a PE before ownership changes.

## Dependencies
- Depends heavily on platform `struct eeh_ops`, PCI core, IOMMU group APIs, OF/RTAS access, PE tree helpers from `eeh_pe.c`, address cache helpers from `eeh_cache.c`, async events from `eeh_event.c`, and sysfs glue from `eeh_sysfs.c`.

## Integration points
- Sits at the center of the EEH subsystem and exports most of the APIs consumed by drivers, debug tooling, and platform code.
- Detection is integrated into low-level MMIO access paths through `eeh_check_failure()`.
- Recovery delegates async event execution to `eeh_driver.c` and `eeh_event.c`.

## Risks
- Concurrency is central: PE isolation, event queueing, and hotplug removal require careful locking across raw spinlocks, mutexes, and PCI rescan locks.
- False positives and repeated checks are expensive; bugs in `get_state()` interpretation can trigger spurious recovery or hide real faults.
- Debugfs fault injection deliberately breaks hardware paths and must remain clearly isolated from production behavior.

## Test/build signals
- Build signals include successful registration of proc/debugfs hooks and resolution of all EEH helper symbols.
- Runtime signals are accurate `/proc/powerpc/eeh` counters, successful freeze detection from MMIO hooks, correct PE thaw/reset behavior, and functioning debugfs recovery/injection paths on pSeries or powernv.
