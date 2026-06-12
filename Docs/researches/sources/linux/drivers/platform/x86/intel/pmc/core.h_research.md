# Research: sources/linux/drivers/platform/x86/intel/pmc/core.h

## Purpose
`core.h` is the private interface and register-definition hub for the Intel PMC driver family. It centralizes register offsets, device IDs, bit definitions, shared structures, extern declarations, and helper prototypes used by the common driver and all platform-specific PMC files.

## Important APIs/Data Structures
- Register constants cover SPT, CNP, ICL, TGL, ADL, MTL, ARL, LNL, PTL, and WCL offsets, MMIO lengths, counter steps, LTR registers, and SSRAM PMC device IDs.
- `struct pmc_bit_map` maps a name, bit mask, and optional blocker-stride field.
- `struct pmc_reg_map` is the key platform contract: it defines bit maps, MMIO offsets, LTR ignore bounds, LPM status/priority/residency fields, PMT GUIDs, and S0ix blocker metadata.
- `struct pmc_info` maps SSRAM-discovered device IDs to `struct pmc_reg_map`.
- `struct pmc` models one PMC instance; `struct pmc_dev` models the platform device across up to `MAX_NUM_PMC` PMCs.
- `struct pmc_dev_info` connects CPU matching to platform data and callbacks.
- `pmc_for_each_mode()` iterates enabled LPM modes in priority order.

## Control Flow
This header has no runtime flow, but it defines the data-driven flow used by `core.c`: CPU match selects `struct pmc_dev_info`; init fills one or more `struct pmc`; debugfs and suspend/resume paths consult each PMC's `struct pmc_reg_map`; telemetry callbacks populate `lpm_req_regs`.

## Dependencies
The header includes ACPI bits and platform-device declarations, and forward-declares `struct telem_endpoint`. It relies heavily on Linux bit macros (`BIT`, `GENMASK`) and exported platform files to provide the extern maps and `pmc_dev_info` instances.

## Integration Points
Every listed PMC `.c` file includes this header. It bridges `ssram_telemetry.c` through shared device IDs and `MAX_NUM_PMC`, bridges PMT telemetry through `struct telem_endpoint` and PMT helper prototypes, and exposes platform descriptors consumed by `core.c` CPU matching.

## Risks
Because this header encodes hardware register contracts, a wrong offset or device ID can break multiple platform files. Adding fields to `struct pmc_reg_map` requires auditing every platform map for default zero semantics. `MAX_NUM_PMC` and `enum pmc_index` must stay aligned with SSRAM telemetry discovery. The `blk` field in `struct pmc_bit_map` is optional, so code paths must not treat all maps as blocker maps.

## Test/Build Signals
Build coverage is broad: any PMC platform object exercises this header. Compile failures catch missing externs or struct field drift. Runtime signals come indirectly through successful mapping, debugfs creation, SSRAM discovery, and telemetry decoding on all supported platforms.
