# Research: sources/linux/drivers/memory/jz4780-nemc.c

## Purpose
This driver configures the Ingenic JZ4740/JZ4780 NAND/external memory controller, sets static-memory timing registers for child devices, exposes helper APIs for NAND/SRAM bank control, and creates child platform devices for valid non-conflicting banks.

## Important APIs/Data Structures
`struct jz_soc_info` captures SoC timing limits. `struct jz4780_nemc` stores lock, device, match data, MMIO base, clock, clock period, and claimed bank bitmap. Exported helpers are `jz4780_nemc_num_banks()`, `jz4780_nemc_set_type()`, and `jz4780_nemc_assert()`. Timing configuration uses `NEMC_SMCRn()` fields and NAND chip-enable control uses `NEMC_NFCSR`.

## Control Flow
Probe allocates state, requests and maps only the used register subset, clears `NEMC_NFCSR`, enables the clock, calculates the clock period, then scans child nodes. Each child must reference at least one valid bank and must not overlap previously accepted banks. For each referenced bank, `jz4780_nemc_configure_bank()` reads bus width and timing properties, converts nanoseconds to cycles, validates field limits, and writes the SMCR register. Successful children are instantiated with `of_platform_device_create()`.

## Dependencies
The driver depends on OF address parsing, platform resources, clock APIs, MMIO accessors, bit operations, and exported definitions in `<linux/jz4780-nemc.h>`.

## Integration Points
It binds to `ingenic,jz4740-nemc` and `ingenic,jz4780-nemc`. Child NAND/SRAM drivers call the exported helpers through their parent device to count banks, select SRAM versus NAND mode, and assert/deassert NAND CE lines.

## Risks
Only 8-bit bus width is currently accepted despite comments about earlier SoCs supporting 16-bit. The register request intentionally excludes EFUSE-overlapping areas, so future register use must revisit the mapped length. Invalid child timing causes that child to be skipped rather than failing the whole controller probe.

## Test/Build Signals
Build should validate exported symbols and SoC match data. Runtime signals include clock enable success, valid clock period, child conflict diagnostics, SMCR programming per child, and working NAND CE/type control from child drivers.
