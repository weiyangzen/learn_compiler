# Research: sources/linux/arch/mips/kernel/machine_kexec.c

## Purpose
This file implements the MIPS architecture side of `kexec` and crash shutdown. It prepares the new kernel image, coordinates SMP CPU shutdown, copies the relocation stub into control-code memory, rewrites the page list into directly accessible virtual addresses, and finally jumps into the new kernel.

## Important APIs/Data Structures
- Key entry points are `machine_kexec_prepare()`, `machine_shutdown()`, `machine_crash_shutdown()`, `machine_kexec()`, and `kexec_reboot()`.
- `reboot_code_buffer`, `kexec_start_address`, and `kexec_indirection_page` are the architectural handoff values consumed by the relocation stub.
- Optional hooks `_machine_kexec_prepare`, `_machine_kexec_shutdown`, `_machine_crash_shutdown`, and `_crash_smp_send_stop` let platform code customize behavior.

## Control Flow
- `machine_kexec_prepare()` validates SMP prerequisites, logs segment info, and optionally lets the UHI path inspect segments for a replacement FDT.
- `machine_shutdown()` runs any platform shutdown hook and asks secondary CPUs to enter `kexec_shutdown_secondary()`, where they spin until the reboot handoff is ready.
- `machine_kexec()` copies `relocate_new_kernel` into the control code page, rewrites the page-list entries through `phys_to_virt()`, marks the current CPU offline, disables interrupts, flushes caches, and releases secondary CPUs.
- `kexec_reboot()` flushes the icache over the copied relocation code and jumps into `reboot_code_buffer`.

## Dependencies
- Uses generic `kexec` structures and flags from `<linux/kexec.h>`.
- Depends on external relocation symbols and, on UHI builds, on FDT parsing helpers from `<linux/libfdt.h>`.
- SMP behavior relies on generic CPU hotplug state and `kexec_nonboot_cpu_func()` support.

## Integration Points
- Bridges generic Linux `kexec` core with MIPS-specific reboot and relocation mechanics.
- Platform code can override preparation and shutdown pieces through the exported function pointers.
- Crashdump and standard `kexec -e` flows both pass through this file.

## Risks
- This code runs at the edge of shutdown with interrupts disabled; bugs are usually fatal and difficult to diagnose.
- Secondary CPU coordination and page-list rewriting must be exact, especially on SMP systems and crash paths.

## Test/Build Signals
- Runtime signals are successful `kexec -e` transitions, correct crash shutdown, and correct FDT handoff on `CONFIG_UHI_BOOT`.
- SMP validation should include non-boot CPU quiescing and handoff synchronization through `kexec_ready_to_reboot`.
