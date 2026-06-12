# Research: sources/linux/arch/arm/xen/enlighten.c

## Purpose
This file performs ARM Xen guest bring-up and runtime integration. It discovers Xen from DT/ACPI, initializes shared structures and per-CPU vCPU state, wires event-channel interrupts, provides Xen-aware reboot/poweroff/timekeeping hooks, and exposes ARM Xen guest services such as unpopulated-memory discovery.

## Important APIs/data structures
- Global Xen state:
  - `xen_start_info`
  - `xen_domain_type`
  - `HYPERVISOR_shared_info`
  - per-CPU `xen_vcpu` and `xen_vcpu_id`
  - `xen_start_flags`
- Time helpers:
  - `xen_read_wallclock()`
  - `xen_pvclock_gtod_notify()`
- CPU/event lifecycle:
  - `xen_starting_cpu()`
  - `xen_dying_cpu()`
  - `xen_arm_callback()`
- Boot/discovery:
  - `fdt_find_hyper_node()`
  - `xen_early_init()`
  - `xen_acpi_guest_init()`
- Reboot/power:
  - `xen_reboot()`
  - `xen_restart()`
  - `xen_power_off()`
- Memory/resource support:
  - `xen_unmap_domain_gfn_range()`
  - `arch_xen_unpopulated_init()` when `CONFIG_XEN_UNPOPULATED_ALLOC`

## Control flow
- Early boot runs `xen_early_init()`, which scans the flattened device tree for `/hypervisor` compatibility, records the Xen version string, sets `xen_domain_type = XEN_HVM_DOMAIN`, initializes Xen feature bits, sets dom0 privilege flags when appropriate, and selects the Xen console for non-initial domains.
- DT probing via `fdt_find_hyper_node()` also detects Xen EFI support from a `uefi` child node.
- CPU bring-up uses `xen_starting_cpu()` to register each CPU’s per-CPU `vcpu_info` page with Xen via `VCPUOP_register_vcpu_info` and then enables the per-CPU event-channel IRQ. `xen_dying_cpu()` disables that IRQ on teardown.
- Event delivery enters `xen_arm_callback()`, which simply calls `xen_evtchn_do_upcall()`.
- `xen_read_wallclock()` reads Xen shared wallclock state with version/retry ordering rules and combines it with local monotonic time. `xen_pvclock_gtod_notify()` pushes wallclock updates back to Xen on clock set or periodic RTC-style resync.
- Reboot and poweroff paths translate Linux notifier events into `SCHEDOP_shutdown` hypercalls with the proper reason.
- `arch_xen_unpopulated_init()` optionally derives extra guest physical address space ranges from Xen DT nodes for scratch-page allocation.

## Dependencies
- Generic Xen subsystems: events, grant tables, features, xenbus, xen-ops, HVM ops, sched ops.
- ARM hypercall interfaces from `asm/xen/hypercall.h`.
- DT, ACPI, IRQ, EFI, reboot, timekeeping, cpuhp, and console frameworks.

## Integration points
- Exports core Xen symbols used by the wider ARM/Xen stack.
- Connects with generic Xen clock, event, memory, and console subsystems.
- Uses DT/ACPI firmware descriptions to complete guest setup.

## Risks
- Early boot discovery is firmware-format sensitive; malformed DT/ACPI information can disable Xen support or misconfigure interrupts.
- Per-CPU `vcpu_info` registration must stay consistent across hotplug cycles.
- Time synchronization crosses hypervisor and kernel timekeeping boundaries, so ordering bugs can produce skew or drift.

## Test/build signals
- Successful boot in a Xen ARM guest with detected Xen version, event-channel IRQ delivery, and working reboot/poweroff.
- Additional signals include correct wallclock behavior and console selection for non-dom0 guests.
