# Research: sources/linux/arch/powerpc/kexec/crash.c

## Purpose
This file implements PowerPC crash-kexec support: stopping CPUs after panic/reset, saving CPU state, running crash shutdown handlers safely, and updating crash-kernel metadata for hotplug-aware flows.

## Important APIs/Data Structures
- CPU-stop logic centers on `crash_ipi_callback()`, `crash_kexec_prepare_cpus()`, `crash_kexec_secondary()`, and `crash_kexec_prepare()`.
- Registered teardown hooks are stored in `crash_shutdown_handles[]` and managed by `crash_shutdown_register()`/`_unregister()`.
- `default_machine_crash_shutdown()` performs the architecture shutdown sequence before the final jump.
- `sync_backup_region_phdr()`, `machine_kexec_post_load()`, `update_crash_elfcorehdr()`, and `update_crash_fdt()` maintain crash-image metadata.
- Hotplug handlers include `arch_crash_hotplug_support()` and `arch_crash_handle_hotplug_event()`.

## Control Flow
On crash entry, the file disables interrupts, records the crashing CPU, and tries to collect all other CPUs via IPI or system-reset fallback. Each CPU saves its state, waits until `time_to_dump`, and then parks. The primary CPU runs registered shutdown hooks inside a `setjmp`/fault-handler safety wrapper, masks interrupts, and then yields to the later machine-kexec path. For crash-image maintenance, the file can resync the backup-region program header, rebuild elfcorehdr contents after memory events, and refresh crash FDT CPU data.

## Dependencies
- Generic kexec/crash core, CPU/IPI support, libfdt, memory hotplug notifications, setjmp/longjmp helpers, and PowerPC debugger hooks.
- `update_cpus_node()` from `core_64.c` and crash-memory helpers elsewhere in the architecture code.

## Integration Points
- Sits between panic/crash entry and the eventual kdump kernel handoff.
- Exposes registration APIs for subsystems that need device shutdown help before crash handoff.
- Supports crash hotplug maintenance for the active crash image.

## Risks
- This is failure-path code executing on a broken system; timeouts, CPU non-responsiveness, and fault containment are first-order concerns.
- The setjmp-based protection around crash shutdown handlers indicates that even registered teardown hooks are considered unsafe.
- Hotplug update logic temporarily invalidates `kexec_crash_image`; misuse can expose transient inconsistency.

## Test/Build Signals
- Built only with crash dump support.
- Validation requires panic/kdump testing, CPU stop reliability, registered shutdown-hook behavior, and crash hotplug update scenarios.
