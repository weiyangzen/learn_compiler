# Research: sources/linux/arch/x86/kernel/apic/apic.c

## Purpose
`apic.c` is the main local-APIC control file for x86. It owns LAPIC enable/disable policy, boot-time mode selection, LAPIC timer calibration and registration, x2APIC enablement, MSI destination encoding helpers, APIC interrupt handlers, and LAPIC suspend/resume state handling.

## Important APIs/data structures
- Global state: `boot_cpu_physical_apicid`, `boot_cpu_apic_version`, `apic_is_disabled`, `apic_intr_mode`, `lapic_timer_period`, `x2apic_mode`, `x2apic_state`, `virt_ext_dest_id`.
- LAPIC MMIO/resource state: `apic_mmio_base`, `mp_lapic_addr`, `lapic_resource`.
- Timer objects: `lapic_clockevent`, per-CPU `lapic_events`.
- EILVT tracking: `eilvt_offsets[]` serializes AMD extended-LVT allocation across CPUs.
- PM snapshot: `apic_pm_state` stores APIC registers across suspend/resume.
- Core APIs:
  - ICR access: `native_apic_icr_write()`, `native_apic_icr_read()`.
  - Timer setup/calibration: `setup_boot_APIC_clock()`, `setup_secondary_APIC_clock()`, `calibrate_APIC_clock()`, `lapic_update_tsc_freq()`.
  - Bring-up/teardown: `setup_local_APIC()`, `clear_local_APIC()`, `disable_local_APIC()`, `lapic_shutdown()`, `apic_ap_setup()`.
  - Mode selection: `apic_intr_mode_select()`, `apic_intr_mode_init()`, `check_x2apic()`, `enable_IR_x2apic()`, `init_apic_mappings()`.
  - MSI helpers: `__irq_msi_compose_msg()`, `x86_msi_msg_get_destid()`.
  - Interrupt entry points: `sysvec_apic_timer_interrupt`, `spurious_interrupt`, `sysvec_spurious_apic_interrupt`, `sysvec_error_interrupt`.

## Control flow
- Early boot parses command-line knobs such as `lapic`, `nolapic`, `noapictimer`, `apic=...`, `apic_extnmi`, and `nox2apic`.
- `apic_intr_mode_select()` decides whether the system stays in PIC mode, virtual-wire mode, or symmetric I/O based on CPU features, MP/ACPI tables, and SMP policy.
- `apic_intr_mode_init()` probes/install the APIC driver, applies platform post-init hooks, then calls `apic_bsp_setup()` to connect the BSP LAPIC, enable the IO-APIC path, and initialize vectors.
- `init_apic_mappings()` validates deadline-timer support and maps the LAPIC MMIO window unless the system is already in x2APIC mode.
- `setup_local_APIC()` programs TPR, SPIV, LVT0/LVT1, optional logical destination state, clears stale ISR state, and invokes driver-specific `setup()` hooks.
- Timer bring-up flows through `setup_boot_APIC_clock()` and `setup_secondary_APIC_clock()`. `calibrate_APIC_clock()` either accepts precomputed frequency information or polls jiffies/TSC/PM timer to determine `lapic_timer_period`, then registers a per-CPU `clock_event_device`.
- x2APIC control flows through `check_x2apic()`, `enable_IR_x2apic()`, `try_to_enable_x2apic()`, `x2apic_enable()/disable()`, and `x2apic_setup()` for AP startup.
- Runtime interrupt paths acknowledge timer, spurious, and APIC error vectors and optionally clear stale ISR/IRR state after kexec-style transitions.
- Suspend uses `lapic_suspend()` to snapshot registers, mask IO-APIC entries, disable local APIC, and disable IRQ remapping; resume reenables x2APIC or xAPIC state, restores registers, and reenables remapping.

## Dependencies
- Heavy dependency on `asm/apic.h` abstractions and the installed `struct apic` driver callbacks.
- Coordinates with IO-APIC code through `enable_IO_APIC()`, `setup_IO_APIC()`, `mask_ioapic_entries()`, `restore_ioapic_entries()`, and `disable_ioapic_support()`.
- Uses clockevents/clocksource infrastructure, PM timer access, TSC, CPU feature detection, ACPI MADT presence, DMI quirks, IRQ remapping, MSI encoding, perf LAPIC hooks, and legacy PIC helpers.
- Exports symbols used elsewhere and by virtualization (`boot_cpu_physical_apicid`, `local_apic_timer_c2_ok`, `setup_APIC_eilvt()`, `x2apic_mode`, `x86_msi_msg_get_destid()`).

## Integration points
- Works with APIC driver implementations from `probe_32.c`, `probe_64.c`, `x2apic_*`, `apic_flat_64.c`, `apic_numachip.c`, and `apic_noop.c`.
- Feeds MSI composition used by `msi.c` and IO-APIC remapping paths.
- Relies on vector management from `vector.c` through `apic_update_vector()` and LAPIC timer vector ownership.
- Hooks into suspend/resume via `syscore` registration and into late init via `lapic_insert_resource()` and `init_lapic_sysfs()`.

## Risks
- Timer calibration is hardware-sensitive; incorrect TSC/PM timer assumptions can disable the LAPIC timer or yield skewed frequencies.
- Switching between xAPIC and x2APIC depends on firmware lock state, IRQ remapping availability, and hypervisor-specific extended-destination support; bad transitions can strand CPUs or make interrupts unreachable.
- `clear_local_APIC()` and `apic_clear_isr()` are defensive against stale hardware state, which implies this code is exposed to kexec/resume edge cases and silicon errata.
- MSI destination encoding warns if APIC IDs exceed addressable ranges without remapping or hypervisor extended-destination support.

## Test/build signals
- Build/config signals are dominated by `CONFIG_X86_32`, `CONFIG_X86_64`, `CONFIG_X86_X2APIC`, `CONFIG_PM`, `CONFIG_SMP`, `CONFIG_X86_PM_TIMER`, `CONFIG_X86_MCE_INTEL`, and thermal/MCE vector options.
- Runtime validation uses verbose `pr_info/pr_warn` output for mode selection, deadline-timer errata, calibration mismatches, stale ISR/IRR state, x2APIC transitions, and suspend/resume anomalies.
- Presence of many early params and late/core initcalls indicates this file is exercised during early boot, CPU bring-up, and suspend/resume rather than through standalone unit tests.
