# Research: sources/linux/arch/x86/include/asm/mpspec.h

## Purpose
Provides the runtime-facing half of x86 Intel MultiProcessor Specification support: size limits, parser entry points, and APIC/CPU presence maps used during SMP discovery.

## Important APIs/Data Structures
- `MAX_MP_BUSSES` and `MAX_IRQ_SOURCES` size the parser's bus and IRQ-source tables, with different values for 32-bit and 64-bit kernels.
- `mp_bus_id_to_type`, `mp_bus_not_pci`, `boot_cpu_physical_apicid`, `boot_cpu_apic_version`, and `phys_cpu_present_map` are the major exported parser/runtime state variables.
- `mpparse_find_mptable()`, `mpparse_parse_early_smp_config()`, `mpparse_parse_smp_config()`, and `e820__memblock_alloc_reserved_mpc_new()` are the early-boot parser hooks.
- `reset_phys_cpu_present_map()` and `copy_phys_cpu_present_map()` are small helper routines around the APIC presence bitmap.

## Control Flow
- Parser entry points become `x86_init_noop` or empty stubs when `CONFIG_X86_MPPARSE` is disabled.
- The file also changes its bus and IRQ limits based on 32-bit vs 64-bit assumptions about cabinet/slot fanout.

## Dependencies
- Depends on `asm/mpspec_def.h` for the on-disk table format, plus x86 init and APIC definitions.
- Optional EISA typing support appears only with `CONFIG_EISA`.

## Integration Points
- Feeds early SMP discovery, APIC enumeration, MP table parsing, and legacy system topology setup.
- The bitmap helpers are used by code that snapshots or resets discovered physical-CPU presence.

## Risks
- Legacy MP parsing is platform-quirk heavy. Incorrect limits or parser enablement can silently lose buses or interrupt sources on edge systems.
- The many stubbed cases mean callers must handle kernels that deliberately omit MP-table parsing support.

## Test/Build Signals
- Build signals are `CONFIG_X86_LOCAL_APIC`, `CONFIG_X86_MPPARSE`, `CONFIG_EISA`, and word size.
- The strong early-boot flavor of the exported functions indicates this contract is validated through SMP bring-up rather than stand-alone unit tests.
