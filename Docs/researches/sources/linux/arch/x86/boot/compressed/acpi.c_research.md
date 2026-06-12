# Research: sources/linux/arch/x86/boot/compressed/acpi.c

## Purpose
This file discovers ACPI tables during compressed-kernel boot, primarily the RSDP and optionally the SRAT, so early boot logic such as KASLR can reason about firmware-described memory topology and immovable regions.

## Important APIs/Data Structures
- Public entry points: `acpi_physical_address get_rsdp_addr(void)` and `int count_immovable_mem_regions(void)` when the relevant configs are enabled.
- Global data: `struct mem_vector immovable_mem[MAX_NUMNODES*2]`.
- Key helpers: `efi_get_rsdp_addr()`, `bios_get_rsdp_addr()`, `scan_mem_for_rsdp()`, `compute_checksum()`, `get_cmdline_acpi_rsdp()`, and `get_acpi_srat_table()`.
- ACPI structures accessed include `acpi_table_rsdp`, `acpi_table_header`, `acpi_table_srat`, and `acpi_srat_mem_affinity`.

## Control Flow
- `get_rsdp_addr()` first uses `boot_params_ptr->acpi_rsdp_addr`, then falls back to EFI discovery, then BIOS memory scanning.
- EFI discovery uses the config table lookup helpers from `efi.c`; BIOS discovery scans EBDA first and then the `0xE0000-0xFFFFF` window in 16-byte steps.
- `count_immovable_mem_regions()` respects `acpi=off`, locates the SRAT, iterates its subtables, and records non-hotpluggable memory affinity ranges into `immovable_mem`.

## Dependencies
- Depends on `misc.h`, `error.h`, local string helpers, `efi.h`, boot parameter definitions, and ACPI/NUMA types.
- `count_immovable_mem_regions()` is compiled only when both `CONFIG_RANDOMIZE_BASE` and `CONFIG_MEMORY_HOTREMOVE` are enabled.

## Integration Points
- `kaslr.c` consumes both `get_rsdp_addr()` and `count_immovable_mem_regions()` to keep randomized placement away from unsuitable memory.
- EFI config-table access is delegated to `efi.c`, while command-line parsing is delegated through compressed cmdline helpers.

## Risks
- Firmware table parsing here runs before the full kernel environment exists, so malformed table lengths or checksums are handled defensively but still carry boot-failure risk.
- The immovable-memory array has a hard cap of `MAX_NUMNODES*2`; excess regions abort the scan rather than partially continuing.
- Command-line ACPI overrides can deliberately bypass the normal boot-parameter path, which is useful but security- and correctness-sensitive.

## Test/Build Signals
- Build signals are config-sensitive object inclusion under `CONFIG_ACPI`.
- Runtime signals include successful RSDP discovery across EFI and BIOS boot modes and stable KASLR behavior on NUMA/hotremove-capable systems.
