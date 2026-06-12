# Research: sources/linux/arch/parisc/kernel/inventory.c

## Purpose
`inventory.c` performs firmware-driven hardware discovery for PA-RISC systems. It identifies the firmware model in use, builds the physical memory map, enumerates discoverable devices, and exposes boot-time platform quirks such as Merced-bus TLB serialization and QEMU `fw_cfg`.

## Important APIs/data structures
- Global boot classification state:
  - `pdc_type`
  - `parisc_cell_num`
  - `parisc_cell_loc`
  - `parisc_pat_pdc_cap`
- Top-level entry points:
  - `setup_pdc()`
  - `do_memory_inventory()`
  - `do_device_inventory()`
- Memory helpers:
  - `set_pmem_entry()`
  - `pagezero_memconfig()`
  - `pat_memconfig()`
  - `sprockets_memconfig()`
- Device helpers:
  - `pat_query_module()`, `pat_inventory()`
  - `legacy_create_device()`, `snake_inventory()`
  - `add_system_map_addresses()`, `system_map_inventory()`

## Control flow
- `setup_pdc()` determines firmware type in priority order:
  - try `pdc_system_map_find_mods()` and classify as `PDC_TYPE_SYSTEM_MAP`
  - on 64-bit, try `pdc_pat_cell_get_number()` and classify as PAT, caching cell/location/PDC capability information
  - otherwise inspect `pdc_model_info()` bus ID and classify supported legacy systems as `PDC_TYPE_SNAKE`
  - unsupported systems panic
- Memory inventory dispatches on `pdc_type`:
  - PAT firmware uses `pdc_pat_pd_get_addr_map()` and filters for usable memory descriptors
  - System Map machines try `pdc_mem_mem_table()` for extended memory ranges
  - Snake falls back to page-zero contiguous memory info
  - bad/empty results fall back to `pagezero_memconfig()`
- Device inventory also dispatches by firmware family:
  - PAT loops `mod_index` through `pdc_pat_cell_module()`, allocates `parisc_device`s, and records PAT module metadata
  - System Map iterates module indices, allocates devices from module addresses/paths, and optionally attaches extra address ranges
  - Snake probes top-level modules and subordinate bus functions via `PDC_MEM_MAP`
- After enumeration, the file prints devices, may enable TLB flush serialization on Merced-bus systems, and conditionally registers a QEMU `fw_cfg` platform device using a base address stashed in page zero.

## Dependencies
- PDC/PAT helpers from `firmware.c`.
- Global memory structures like `pmem_ranges` and `npmem_ranges`.
- Parisc bus/device APIs: `alloc_pa_dev()`, `register_parisc_device()`, `init_parisc_bus()`, `print_parisc_devices()`, `walk_central_bus()`.
- Page-zero firmware fields and machine capability helpers like `machine_has_merced_bus()` and `running_on_qemu`.

## Integration points
- This file bridges firmware data into the generic Linux resource/device model used by the rest of the arch and drivers.
- `do_memory_inventory()` feeds the boot memory setup with normalized `pmem_ranges`.
- `do_device_inventory()` populates `parisc_device` instances that later drivers bind against.
- PAT capability bits captured here affect later TLB-flush behavior on SMP 64-bit machines.

## Risks
- Firmware-dependent paths vary significantly; unsupported or partially implemented PDC calls degrade to fallback logic that may miss memory or devices.
- PAT module discovery allocates temporary buffers per module and depends on correctly interpreting opaque module fields and views.
- Page-zero fallback only supports a single contiguous memory range and explicitly does not handle some >4 GB legacy cases.
- The file assumes it may run only during init; many tables and strings are boot-time only.

## Test/build signals
- Boot logs provide strong signals: firmware type detection, PAT revision/capability printouts, memory warnings, and the final device list.
- Config-sensitive paths depend on `CONFIG_64BIT`, `CONFIG_PA20`, `CONFIG_SMP`, and `CONFIG_FW_CFG_SYSFS`.
- Robust validation requires representative PAT, System Map, Snake, and QEMU environments because all three inventory strategies are materially different.
