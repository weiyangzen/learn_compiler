# Research: sources/linux/arch/x86/kernel/apic/x2apic_uv_x.c

## Purpose
This file implements x86 APIC and platform initialization support for SGI/HPE UV systems, covering both hubbed UV hardware and newer hubless variants. It detects UV firmware signatures from ACPI/UV systab data, selects the UV APIC driver, derives socket/pnode/gnode mappings, builds per-hub and per-CPU topology state, maps UV-specific MMIO windows, and exposes limited identification state through procfs.

## Important APIs/Data Structures
- `struct apic apic_x2apic_uv_x`: APIC driver registration with UV-specific IPI send and secondary CPU wakeup callbacks.
- `struct uv_hub_info_s uv_hub_info_node0`, `void **__uv_hub_info_list`, `DEFINE_PER_CPU(struct uv_cpu_info_s, __uv_cpu_info)`: global/per-node/per-CPU UV topology and addressing state exported to the rest of the architecture code.
- `uv_cpuid` anonymous struct: cached APIC/socket/pnode/nasid/gpa shift and mask values derived from CPUID and UV MMRs.
- `uv_undefined()`: exported fallback for undefined UV MMR accesses, either panicking or logging based on `disable_uv_undefined_panic`.
- UV systab decode helpers: `decode_uv_systab()`, `decode_gam_params()`, `decode_gam_rng_tbl()`, `build_uv_gr_table()`, `build_socket_tables()`.
- APIC path entry points: `uv_send_IPI_one()`, `uv_send_IPI_mask*()`, `uv_wakeup_secondary()`, `uv_probe()`, `uv_system_init()`.
- Early boot configuration knobs: `parse_mem_block_size()` via `early_param("uv_memblksize", ...)`.

## Control Flow
Early detection starts with `uv_acpi_madt_oem_check()` and `uv_set_system_type()`, which inspect ACPI OEM IDs plus optional UV systab arch-type data to determine whether the machine is hubbed UV, hubless UV, or not UV. On hubbed systems, `early_set_hub_type()`, `early_get_pnodeid()`, `early_get_apic_socketid_shift()`, `uv_tsc_check_sync()`, and `early_set_apic_mode()` collect hardware addressing and timing details before the APIC driver is committed.

The runtime initialization entry is `uv_system_init()`. It dispatches to `uv_system_init_hub()` for hubbed platforms or `uv_system_init_hubless()` for hubless systems. The hubbed path maps low MMRs, initializes the UV BIOS interface, decodes the UV systab GAM tables, builds socket/node/pnode conversion tables, initializes `uv_hub_info_s`, allocates per-blade hub records plus the per-node pointer table, then links each CPU’s `uv_cpu_info_s` to the right hub. After topology is established it maps high GRU/MMR/MMIOH windows, configures NMI handling, runs `uv_cpu_init()`, registers VGA redirection, and creates deprecated procfs files. The hubless path is shorter: set up hubless NMI handling, initialize BIOS, decode systab, set the memory block size, create procfs entries, and prefer ACPI reboot if EFI reboot is unavailable.

Once active, the APIC driver routes IPIs through UV global MMRs rather than a standard APIC fabric. `uv_send_IPI_*()` and `uv_wakeup_secondary()` compute destination pnode values from APIC IDs and write `UVH_IPI_INT`. The file also exports topology queries such as `is_uv_system()`, `is_uv_hubbed()`, and `uv_get_hubless_system()`.

## Dependencies
- Linux core facilities: ACPI, EFI, procfs, PCI, memory hotplug, cpuhotplug, cpumasks, early ioremap/memremap, NUMA, reboot handling.
- x86 UV headers and helpers: `<asm/uv/uv_mmrs.h>`, `<asm/uv/uv_hub.h>`, `<asm/uv/bios.h>`, `<asm/uv/uv.h>`.
- APIC/x2APIC infrastructure from `<asm/apic.h>` and `arch/x86/kernel/apic/local.h`.
- Memory mapping helpers such as `init_extra_mapping_wb()` / `init_extra_mapping_uc()` and platform topology helpers like `topology_get_domain_shift()`.

## Integration Points
- Registered through `apic_driver(apic_x2apic_uv_x)`, so x86 APIC selection can hand control to this file.
- Exports `uv_undefined`, `uv_get_hubless_system`, `uv_get_archtype`, `is_uv_system`, `is_uv_hubbed`, `__uv_hub_info_list`, `uv_possible_blades`, and `sn_rtc_cycles_per_second` for other UV and architecture code.
- Consumes UV BIOS services through `uv_bios_init()` / `uv_bios_get_sn_info()`.
- Registers `pci_register_set_vga_state(uv_set_vga_state)` to integrate legacy VGA decode routing with PCI.
- Creates deprecated `/proc/sgi_uv/{archtype,hubbed,hubless}` nodes while steering users toward `/sys/firmware/sgi_uv/...`.

## Risks
- This file is hardware- and firmware-sensitive: incorrect UV systab revision, malformed GAM tables, or missing MMR definitions can disable UV support or produce partial topology setup.
- Several paths depend on exact socket/pnode/APIC shift math; mistakes here would misroute IPIs or map the wrong MMIO apertures.
- The file mixes early-boot remapping, late allocations, and exported global state. Failures in allocation or decode paths can leave UV support partially initialized.
- Deprecated procfs interfaces remain present and are only guarded by warning messages, which can prolong dependence on old userspace behavior.
- `uv_undefined()` can be configured to log rather than panic, which avoids immediate crashes but may allow execution after severe hardware interface misuse.

## Test/Build Signals
- Built as part of the x86 kernel APIC code; successful compilation depends on UV-related config and headers resolving correctly.
- Boot-time `pr_info()` and `pr_err()` messages are the primary validation signals: hub type, GAM ranges, pnode/socket counts, mapped windows, and TSC sync status are all logged.
- Functional runtime signals include successful CPU wakeup/IPI delivery, correct NUMA/topology population, and presence of the UV procfs/sysfs state.
- There are no dedicated unit tests in this file; validation is effectively platform boot and SMP bring-up on UV hardware or firmware-faithful emulation.
