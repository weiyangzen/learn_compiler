# Research: sources/linux/drivers/platform/mellanox/mlxbf-pmc.c

## Purpose
`mlxbf-pmc.c` implements the BlueField performance monitoring counters driver. It discovers performance-counter/register blocks from firmware properties, maps or securely addresses their register regions, and exposes per-block hwmon sysfs groups for event selection, counter reads, counter resets, enable control, clock counting, and register-style telemetry.

## Important APIs and Data Structures
- The driver registers as `mlxbf-pmc` for ACPI IDs `MLNXBFD0`, `MLNXBFD1`, and `MLNXBFD2`, selecting BF1, BF2, or BF3 event sets.
- `struct mlxbf_pmc_context` holds global driver state: block count/name arrays, per-block metadata, hwmon group list, secure-register support, enabled APT/LLT/MSS masks, tile count, and event-set type.
- `struct mlxbf_pmc_block_info` stores each block's mapped base, size, counter count, counter type, dynamically allocated attributes, and attribute group.
- `struct mlxbf_pmc_attribute` wraps `struct device_attribute` with block and counter indexes.
- Large static `struct mlxbf_pmc_events` tables map block-specific event numbers to names for PCIe, SMGEN, TRIO, ECC, MSS, HNF, L3 cache, LLT, clock, GGA, APT, EMI, PRNF, and MSN blocks.
- Secure and direct register access are abstracted by `mlxbf_pmc_read()`, `mlxbf_pmc_write()`, `mlxbf_pmc_secure_read()`, and `mlxbf_pmc_secure_write()`.

## Control Flow
- Probe validates the BlueField SiP UUID, allocates the global `pmc` context, determines whether ACPI provided `sec_reg_block`, checks the minimum SiP service version when secure register access is required, then reads block metadata properties.
- `mlxbf_pmc_map_counters()` iterates the declared block names, skips unavailable tiles or disabled BF3 APT/LLT/MSS/EMI blocks, reads each block's four-value property array, maps the MMIO region or stores the physical address for secure SMC access, and creates a hwmon group for supported blocks.
- Event lookup flows through `mlxbf_pmc_event_list()`, `mlxbf_pmc_get_event_num()`, and `mlxbf_pmc_get_event_name()`, using substring matching on block names and event-set-specific tables.
- Counter programming has specialized paths for L3 cache selection registers, CR-space paired selector fields, and generic perfmon config registers. Generic counters program control, event, and accumulator selector state through packed 64-bit config writes.
- Sysfs `counter*`, `event*`, `event_list`, `enable`, and `count_clock` callbacks call the appropriate read/write helpers based on block type and whether the block is L3 cache or CR-space.
- Register-style blocks expose one sysfs attribute per event-table entry, using the event number as the register offset.

## Dependencies
- Uses ACPI/device properties, Arm SMCCC, PSCI return codes, hwmon registration, reg access through `readl/readq/writel/writeq`, bitfield helpers, and string helpers.
- Requires firmware or ACPI properties `block_num`, `block_name`, optional `tile_num`, optional enable masks, optional `sec_reg_block`, and per-block arrays of address, size, counter count, and type.
- Depends on BlueField firmware support for secure register SMC commands when `sec_reg_block` is present.

## Integration Points
- User space reads and programs counters through hwmon device `bfperf` and per-block subdirectories.
- ACPI selects the event table generation and supplies the physical performance register topology.
- Secure register mode integrates with ATF to mediate register access instead of mapping MMIO directly.
- Counter and register offsets are hardware ABI details shared with BlueField SoC performance blocks.

## Risks
- The driver uses a single global `pmc` pointer, so multiple instances would collide.
- Block matching is substring based; ambiguous names can select the wrong event table if ACPI naming changes.
- `mlxbf_pmc_valid_range()` enforces 8-byte alignment and size even for some blocks that have 32-bit accesses elsewhere, so new block types need careful validation.
- Sysfs event-list output uses `strcat()` into the page buffer with manual length tracking; oversized event tables are truncated when `PAGE_SIZE` would be exceeded.
- Secure-register mode stores physical addresses in `void __iomem *` fields for SMC calls, which is intentional but easy to misuse in future direct-access code.

## Test and Build Signals
- Build with the Mellanox platform PMC driver enabled and with hwmon, ACPI, ARM SMCCC, and PSCI headers available.
- Probe success creates a `bfperf` hwmon device with one group per supported block; unsupported blocks emit warnings and are skipped.
- Runtime tests should read `event_list`, program events by name and number, read counters, reset counters with zero writes, toggle L3/CR-space `enable`, and verify secure-access error mapping for unsupported or access-violating SMC returns.
- BF1/BF2/BF3 ACPI IDs should be tested separately because event tables and block filtering differ by generation.
