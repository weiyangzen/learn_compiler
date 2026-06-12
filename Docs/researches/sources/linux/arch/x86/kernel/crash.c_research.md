# Research: sources/linux/arch/x86/kernel/crash.c

## Purpose
This file provides x86-specific crash-kexec support. It stops other CPUs, shuts down local interrupt hardware, saves CPU state, builds ELF core headers for the crash kernel, and supports crash hotplug updates of the ELF core header.

## Important APIs/data structures
- `native_machine_crash_shutdown()`: architecture shutdown path before entering the crash kernel.
- `crash_smp_send_stop()` and `kdump_nmi_shootdown_cpus()`: CPU stop/shootdown helpers.
- `struct crash_memmap_data`: helper for building boot-time E820-style memmaps for the crash kernel.
- `prepare_elf_headers()` and `crash_load_segments()`: build and place ELF headers.
- `crash_setup_memmap_entries()`: populates crash-kernel `boot_params` E820 entries.
- `arch_crash_handle_hotplug_event()`: hotplug-time ELF core header regeneration.

## Control flow
- In a crash, `native_machine_crash_shutdown()` disables interrupts, stops peer CPUs, disables virtualization and Intel PT, clears IO-APIC/LAPIC/HPET state, completes guest encryption callbacks, and saves the crashing CPU registers.
- For `kexec_file_load`, `prepare_elf_headers()` walks RAM resources, excludes low memory, crashkernel reservations, and CMA ranges, then builds ELF64 headers for the dump kernel.
- `crash_setup_memmap_entries()` prepares a restricted E820 map for the crash kernel by combining low RAM, ACPI, reserved resources, crashkernel memory, and filtered crash reservations.
- With crash hotplug enabled, the file can recompute the ELF core header and replace the existing segment when CPUs or memory change.

## Dependencies
- Generic kexec/kdump infrastructure, ELF core header helpers, memblock/vmalloc, and system resource walkers.
- APIC, IO-APIC, HPET, NMI shootdown, Intel PT, SEV, and virtualization emergency-disable helpers.
- E820 and boot parameter types for passing memory layout into the crash kernel.

## Integration points
- Overrides the weak panic-path SMP stop helper.
- Supplies x86 crash segments and memmap entries to kexec file loading.
- Coordinates with confidential-computing guest hooks via `enc_kexec_begin()`/`finish()`.
- Hooks crash hotplug support into the generic kexec crash image update path.

## Risks
- Crash paths run in a severely degraded environment; any extra locking or allocation assumptions are dangerous.
- Incorrect memory-range exclusion can corrupt the crash kernel or omit dumpable RAM.
- CPU shootdown and APIC teardown must be idempotent and work even if hardware state is already broken.

## Test/build signals
- Feature coverage depends on `CONFIG_KEXEC_FILE`, `CONFIG_CRASH_HOTPLUG`, `CONFIG_SMP`, `CONFIG_X86_IO_APIC`, and timer/guest-encryption options.
- Runtime validation includes successful kdump boot, correct `elfcorehdr` contents, and safe updates after CPU or memory hotplug.
