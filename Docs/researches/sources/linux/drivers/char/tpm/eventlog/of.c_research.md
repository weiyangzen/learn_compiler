# Research: sources/linux/drivers/char/tpm/eventlog/of.c
## Purpose
This file reads TPM firmware measurement logs from device tree metadata. It supports both direct `linux,sml-base` / `linux,sml-size` properties and a reserved-memory fallback path.

## Important APIs/Data Structures
- `tpm_read_log_of()` is the exported OF reader.
- `tpm_read_log_memory_region()` maps a reserved memory region referenced by the parent DT node.
- Uses `struct resource` for reserved-memory translation and `struct tpm_bios_log` for storage.
- Sets `TPM_CHIP_FLAG_ALWAYS_POWERED` when the DT node advertises `powered-while-suspended`.

## Control Flow
`tpm_read_log_of()` first finds the parent device-tree node and records always-powered behavior if declared. It then tries to read `linux,sml-size` and `linux,sml-base`; if both are absent, it falls back to `tpm_read_log_memory_region()`. If both exist, it decodes endianness differently for IBM vTPM versus physical TPM compatibles, validates nonzero size, duplicates the firmware log into managed memory, and returns a format code based on `TPM_CHIP_FLAG_TPM2`.

## Dependencies
- OF helpers such as `of_get_property()`, `of_property_match_string()`, and `of_reserved_mem_region_to_resource()`.
- Memory mapping helpers including `devm_memremap()` and `__va()`.
- Shared TPM definitions from `../tpm.h` and eventlog declarations from `common.h`.

## Integration Points
- Used as the final fallback by `tpm_read_log()` in `common.c`.
- Propagates power-management hints into the broader TPM runtime through `TPM_CHIP_FLAG_ALWAYS_POWERED`.
- Supplies raw eventlog bytes consumed by the TPM1 or TPM2 seqfile parsers.

## Risks
- The direct `__va(base)` copy path assumes the firmware log is directly addressable in kernel virtual memory, which is architecture-sensitive.
- Endianness handling differs for IBM vTPM handover versus physical TPM firmware, so compatible-string mismatches would corrupt log parsing.
- Reserved-memory mapping returns a live remapped region instead of a copied buffer, which makes buffer lifetime depend on devm-managed mappings rather than a private allocation.

## Test/Build Signals
- Compiled only when `CONFIG_OF` adds `eventlog/of.o`.
- Operational signals include warnings for empty log areas and propagation of `-ENODEV` when no suitable OF metadata exists.
- The code path around `powered-while-suspended` is a runtime build signal for PM integration with `tpm_pm_suspend()`.
