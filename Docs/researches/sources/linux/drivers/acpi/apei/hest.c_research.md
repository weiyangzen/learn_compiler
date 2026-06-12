# Research: sources/linux/drivers/acpi/apei/hest.c

## Purpose
This file parses the ACPI Hardware Error Source Table and turns generic error source entries into platform devices for GHES. It also inspects machine-check-related HEST records to decide whether firmware-first corrected machine check handling should be enabled.

## Important APIs/data structures
- `apei_hest_parse()` is the generic table walker used by all local parse passes.
- `hest_esrc_len()` computes per-entry length, including variable IA32 bank arrays.
- `hest_parse_ghes_count()`, `hest_parse_ghes()`, and `hest_ghes_dev_register()` build the GHES platform-device population.
- `mces` caches CMC/MC/DMC entries so GHES_ASSIST structures can be recognized and skipped.

## Control flow
- `acpi_hest_init()` exits early if parsing is disabled, fetches `ACPI_SIG_HEST`, runs the corrected-machine-check parse pass, counts GHES entries, and registers one `GHES` platform device per enabled generic source.
- The generic walker validates entry lengths and table bounds for each HEST error source, skipping GHES_ASSIST entries tied to MCA records.
- GHES device creation checks for duplicate source IDs, stores the HEST entry pointer in platform data, and registers the device for later handling by `ghes.c`.

## Dependencies
- Depends on ACPI HEST/APEI/GHES structures, platform-device registration, and architecture hooks such as `arch_apei_enable_cmcff()`.

## Integration points
- Produces the platform devices consumed by the GHES platform driver.
- Uses global `hest_disable` state to communicate absence or disablement to later APEI initialization code.

## Risks
- Firmware table corruption directly impacts entry-size computation and device creation.
- Duplicate generic source IDs are treated as fatal because they would break downstream source ownership.
- GHES_ASSIST handling is selective and tied to cached MCA entries, so unusual firmware layouts could be misinterpreted.

## Test/build signals
- Successful init logs `Table parsing has been initialized.`
- Failure signals include explicit warnings for unknown source types, table overflow, duplicate source IDs, and table fetch errors.
