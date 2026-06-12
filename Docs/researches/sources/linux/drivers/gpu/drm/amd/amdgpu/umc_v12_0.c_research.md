# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v12_0.c

## Purpose
`umc_v12_0.c` implements UMC 12.0 RAS support for AMDGPU. It queries and clears memory-controller ECC status, classifies correctable/uncorrectable/deferred errors, converts MCA/UMC error addresses into physical retired-page records, integrates with ACA error parsing, and exposes the `umc_v12_0_ras` operation table.

## Important APIs/Data Structures
- `get_umc_v12_0_reg_offset()` maps node, UMC instance, and channel instance to PCI extended register offsets with node and cross-node spacing.
- `umc_v12_0_is_deferred_error()`, `umc_v12_0_is_uncorrectable_error()`, and `umc_v12_0_is_correctable_error()` classify `MCUMC_STATUS` bits.
- `umc_v12_0_query_ras_error_count()` and `umc_v12_0_query_ras_error_address()` are the RAS hardware callbacks.
- `umc_v12_0_get_retire_flip_bits()` derives bad-page address-expansion bits from UMC count, NPS partition mode, and HBM type.
- `umc_v12_0_convert_error_address()` calls PSP RAS address translation and expands one MCA address into all possible retired physical pages.
- `umc_v12_0_aca_bank_parser()` parses ACA banks and logs CE/UE/deferred counts.
- `umc_v12_0_update_ecc_status()` logs deferred ECC pages, reserves bad pages, and schedules delayed retirement persistence after recovery.
- `umc_v12_0_ras` wires RAS callbacks, ACA late init, address conversion, MCA IPID parsing, poison mode, and flip-bit helpers.

## Control Flow
Error-count queries loop all active UMC channels through `amdgpu_umc_loop_channels()`, read each channel's `MCUMC_STATUS`, classify status three ways, accumulate per-MCM CE/UE/DE counters, then reset the OdEcc counter. Address queries loop the same channels, skip empty status, optionally clear status when address reporting is disabled, and for UE or deferred errors read `MCUMC_ADDRT0`, build a `ta_ras_query_address_input`, invoke PSP translation, expand retired pages, fill `ras_err_data`, and clear status.

Initialization programs APIC-style CE interrupts and initializes OdEcc counters. Late RAS init first performs common UMC late init and then binds ACA metadata. ACA parsing decodes banks, updates UMC ECC status, determines error count from MISC0 or retire-unit accounting, and caches the ACA bank error. Deferred ECC status updates validate UMC IPID fields, convert MCA address to PA, log the page in the RAS ECC radix tree, reserve all bad pages in the affected row, and schedule delayed retirement work during recovery.

## Dependencies
This file depends on AMDGPU RAS, UMC, PSP RAS address query, SMUIO socket identification, GMC partition and VRAM metadata, ACA bank/cache helpers, radix-tree ECC logging, and generated UMC 12.0/MP register offset and mask headers. Register access uses `RREG64_PCIE_EXT`, `WREG64_PCIE_EXT`, and `WREG32_PCIE_EXT`.

## Integration Points
`gmc_v9_0.c` and related memory-controller setup can install `umc_v12_0_ras` as `adev->umc.ras`. Generic RAS code calls the hardware ops for count/address queries and late init. ACA infrastructure calls the registered UMC ACA parser. MCA/UMC code calls the exported classification and address-conversion hooks through `struct amdgpu_umc_ras`.

## Risks
- Address retirement depends on correct flip-bit configuration for UMC count, NPS mode, and HBM/HBM3E type; unsupported UMC counts leave retirement configuration incomplete.
- Deferred error handling treats poison-mode support as part of classification, so changes in poison-mode policy affect CE/UE/DE accounting.
- PSP address translation failures prevent retired-page records from being produced.
- Register offsets combine logical channel remapping, node distance, and cross-node offsets; mistakes can read or clear the wrong channel.
- `umc_v12_0_convert_error_address()` expands multiple physical pages per MCA address, so downstream capacity and duplicate handling matter.

## Test/Build Signals
- Build signal: generated UMC 12.0, MP 13.0.6, ACA, PSP RAS, and AMDGPU RAS symbols must resolve.
- Runtime signal: CE/UE/DE counts should match injected MCA status bits and reset after queries.
- Address signal: UE/deferred injections should produce `amdgpu_umc_fill_error_record()` entries with expected channel, UMC instance, and physical pages.
- Recovery signal: deferred errors discovered during RAS recovery should schedule page-retirement delayed work.
