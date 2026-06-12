# Research: sources/linux/arch/x86/kernel/setup.c

## Purpose
- Houses the bulk of x86 architecture boot setup: boot-parameter translation, early reservations, E820/memblock initialization, initrd relocation, firmware/setup-data parsing, kernel resource registration, and the top-level `setup_arch()` sequence.

## Important APIs/Data Structures
- Global boot state: `boot_params`, `boot_cpu_data`, `new_cpu_data`, `apm_info`, `ist_info`, `sysfb_primary_display`, `edd`, `command_line`.
- Early allocation/reservation helpers: `extend_brk()`, `reserve_brk()`, `early_reserve_memory()`, `memblock_x86_reserve_range_setup_data()`.
- Initrd and setup-data handling: `get_ramdisk_image()`, `get_ramdisk_size()`, `relocate_initrd()`, `early_reserve_initrd()`, `reserve_initrd()`, `parse_setup_data()`, `parse_boot_params()`.
- Resource/memory shaping: `setup_kernel_resources()`, `trim_snb_memory()`, `trim_bios_range()`, `e820_add_kernel_range()`, `arch_reserve_crashkernel()`.
- Top-level orchestrator: `setup_arch()`.

## Control Flow
- `setup_arch()` starts from early CPU/IDT/static-call/ioremap bring-up, command-line handling, and OEM hooks, then reserves critical memory before publishing all RAM into memblock.
- It parses boot params and chained `setup_data` records for E820 extensions, DTB, EFI, IMA buffers, kexec handover data, and RNG seeds.
- After E820 setup it configures NX, early params, EFI, DMI/hypervisor/platform probes, TSC/ROM probing, and kernel text/data/bss resource insertion.
- It derives RAM limits, initializes memblock-backed physical mappings, reserves real-mode trampoline space, sets up page tables, firmware tables, ACPI, NUMA/SMP topology, crashkernel, consoles, and late architecture facilities like mcheck and unwind state.
- Separate helpers manage initrd relocation into directly mapped memory when necessary and reserve associated ranges across early/late memory phases.

## Dependencies
- This file depends on nearly every early x86 subsystem: E820, memblock, EFI, ACPI, ROM probing, APIC/IO-APIC, MTRR/GART, hypervisor detection, random/IMA/kexec handover, KASLR, mem encryption, kasan, sysfb, and OEM/x86_init hooks.

## Integration Points
- `setup_arch()` is the central architecture entrypoint invoked by generic kernel start-up.
- It feeds later code through populated globals, reserved resources, initialized page tables, firmware tables, and command-line/bootloader metadata.

## Risks
- Ordering is the dominant risk: many helpers assume earlier reservations or feature detection already happened, and violating that can overwrite bootloader/firmware data or mis-map RAM.
- The file deliberately repairs bad firmware inputs (E820/kernel-range mismatches, Sandy Bridge bad pages, BIOS low-memory lies), so regressions can be highly platform-specific.
- Initrd relocation, setup-data parsing, and EFI reservation all operate before the system is fully initialized, making failure handling constrained.

## Test/Build Signals
- Numerous initcall/early hooks (`__initcall`, notifier registration, boot-parameter parsing) define strict lifecycle stages.
- Runtime signals include boot logs for command line, NX status, initrd moves, reserved-memory quirks, secure boot state, and many architecture feature bring-up steps.

