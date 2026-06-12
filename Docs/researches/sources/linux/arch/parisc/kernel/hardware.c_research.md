# Research: sources/linux/arch/parisc/kernel/hardware.c

## Purpose
`hardware.c` is the static hardware identification database for PA-RISC. It maps firmware-reported hardware IDs and CPU hversions to human-readable machine/device names and internal `enum cpu_type` values.

## Important APIs/data structures
- `hp_hardware_list[]`: large `__initdata` table of `struct hp_hardware` entries keyed by `hw_type`, `hversion`, and `sversion`.
- `hp_cpu_type_mask_list[]`: `__initdata` mask table translating hversion model fields to `enum cpu_type`.
- `cpu_name_version[][2]`: string table mapping `enum cpu_type` to marketing name and PA level.
- `parisc_hardware_description(struct parisc_device_id *id)`: lookup helper returning descriptive device/system strings.
- `parisc_get_cpu_type(unsigned long hversion)`: interprets PDC model hversion and returns the internal CPU family.

## Control flow
- This file is mostly declarative data.
- `parisc_hardware_description()` linearly scans `hp_hardware_list[]` until the sentinel `HPHW_FAULTY` entry, then falls back to generic names for some `hw_type` cases (`Unknown machine`, `MUX port`, `RS-232 port`, `Memory`, or `unknown device`).
- `parisc_get_cpu_type()` extracts the model field from `hversion`, walks `hp_cpu_type_mask_list[]`, and returns the first matching CPU type; failure is fatal and calls `panic()`.

## Dependencies
- `asm/hardware.h` supplies `struct hp_hardware`, `struct parisc_device_id`, hardware type constants, and `enum cpu_type`.
- Consumers typically obtain IDs from firmware inventory/PDC model code rather than from this file itself.

## Integration points
- Device enumeration paths can call `parisc_hardware_description()` when printing or registering devices discovered by firmware.
- CPU setup code can call `parisc_get_cpu_type()` on PDC model hversion values, then use `cpu_name_version` for presentation or feature selection.
- Because the data tables are `__initdata`, this file is intended for boot-time classification only.

## Risks
- The main risk is stale or incomplete tables. Unknown entries degrade to generic strings, but unknown CPU hversions hard-fail through `panic()`.
- Duplicate or overlapping masks in `hp_cpu_type_mask_list[]` rely on ordering; incorrect order would misclassify CPUs.
- Since the table is boot-time only, callers must not retain pointers into `__initdata` after init memory is discarded.

## Test/build signals
- Build signal is mainly successful compilation of the large static tables.
- Runtime signal is correct platform/device naming in boot logs and successful CPU family detection without panicking.
- The fallback paths in `parisc_hardware_description()` provide limited resilience for partially missing device coverage.
