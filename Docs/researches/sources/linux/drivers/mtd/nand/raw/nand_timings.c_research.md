# Research: sources/linux/drivers/mtd/nand/raw/nand_timings.c

## Purpose

`nand_timings.c` centralizes ONFI SDR and NVDDR timing tables and helper functions for raw NAND interface configuration. It supplies reset-mode timing, finds the closest ONFI timing mode for a requested timing set, and fills `struct nand_interface_config` instances from ONFI mode numbers while patching dynamic timing values from the detected chip parameter page.

## Important APIs/Data Structures

- `onfi_sdr_timings[]` and `onfi_nvddr_timings[]` hold static ONFI mode configurations.
- `nand_get_reset_interface_config()` returns the shared SDR mode 0 reset configuration.
- `onfi_find_closest_sdr_mode()` and `onfi_find_closest_nvddr_mode()` search from fastest to slowest mode for one that satisfies requested timings.
- `onfi_fill_interface_config()` dispatches to SDR or NVDDR fill helpers.
- `struct nand_interface_config`, `struct nand_sdr_timings`, and `struct nand_nvddr_timings` are the primary data structures being populated and compared.

## Control Flow

Consumers request either a reset config or a mode-specific config. For a fill request, `onfi_fill_interface_config()` checks the requested interface type, copies the matching static table entry, and then overwrites timing fields that cannot be inferred from the mode alone. SDR fills patch `tPROG`, `tBERS`, `tR`, and `tCCS` from `chip->parameters.onfi`; NVDDR fills patch those plus fast `tCAD` when advertised.

Closest-mode selection walks timing tables from the highest mode toward mode 1 and compares every relevant minimum or maximum constraint. The first mode whose ONFI timings are at least as permissive as the requested timings is returned; otherwise mode 0 is used.

## Dependencies

The file depends on kernel error/export helpers and raw NAND internals. It consumes `chip->parameters.onfi`, which is populated by ONFI detection, and is used by manufacturer-specific timing callbacks and controller setup-interface negotiation.

## Integration Points

Manufacturer files such as Toshiba and SanDisk call `onfi_fill_interface_config()` before `nand_choose_best_sdr_timings()`. Controller drivers use interface configs when validating or programming bus timings. The legacy command path uses interface timings indirectly for tCCS wait calculation.

## Risks

Timing units are picoseconds internally, while ONFI parameter-page values are stored in microseconds or nanoseconds; conversion mistakes would create hard-to-debug bus instability. The helper trusts the requested timing mode index except for `WARN_ON` bounds checks. Non-ONFI chips fall back to conservative dynamic maximum values, which may be safe but slow. The closest-mode search compares many fields manually, so missing a field could overstate compatibility.

## Test/Build Signals

Build signals include successful references to `nand_get_reset_interface_config()`, `onfi_find_closest_sdr_mode()`, `onfi_find_closest_nvddr_mode()`, and `onfi_fill_interface_config()`. Runtime signals include successful controller setup-interface negotiation at expected ONFI modes, stable high-speed reads/writes, and fallback to mode 0 when a requested timing set is stricter than all faster modes.
