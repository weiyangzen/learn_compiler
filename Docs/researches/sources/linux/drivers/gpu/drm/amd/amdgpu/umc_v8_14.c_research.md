# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v8_14.c

## Purpose
`umc_v8_14.c` implements a compact UMC 8.14 RAS backend focused on GECC counter initialization, CE/UE counter queries, and counter clearing. It does not provide address-query support.

## Important APIs/Data Structures
- `get_umc_v8_14_reg_offset()` computes per-UMC/channel register offsets.
- `umc_v8_14_query_correctable_error_count()` reads `GeccErrCnt`.
- `umc_v8_14_query_uncorrectable_error_count()` reads `GeccUnCorrErrCnt`.
- `umc_v8_14_query_ras_error_count()` loops channels, accumulates CE/UE counts, then clears counters.
- `umc_v8_14_err_cnt_init()` enables APIC-style CE interrupts and initializes GECC counters.
- `umc_v8_14_ras` exports RAS hardware count ops and counter init.

## Control Flow
RAS count query loops all channels through `amdgpu_umc_loop_channels()`. Each channel offset is computed from UMC and channel instance, then CE and UE fields are read from the GECC counter register and accumulated into `ras_err_data`. After all channels are queried, the code clears the GECC counter on every channel. Initialization loops channels and writes `GeccErrInt` plus the counter init value.

## Dependencies
The file depends on AMDGPU RAS/UMC helpers, generated UMC 8.14 register offsets and masks, and PCI MMIO register helpers. It uses `amdgpu_umc_loop_channels()` for topology traversal.

## Integration Points
`gmc_v12_0.c` can install `umc_v8_14_ras` for matching hardware. Generic RAS code calls `.query_ras_error_count` and `.err_cnt_init`; no `.query_ras_error_address` hook is exposed.

## Risks
- UE count uses the same `UMC_V8_14_CE_CNT_INIT` subtraction as CE count; this assumes the uncorrectable field uses the same baseline semantics.
- Lack of address-query support means this backend cannot fill retired-page records from UMC 8.14 errors.
- Counter-only accounting can miss detail available in MCA status registers if future hardware exposes richer status.

## Test/Build Signals
- Build signal: generated UMC 8.14 register field names must resolve.
- Runtime signal: CE and UE counter fields should increment, be reported, and clear back to init baseline after query.
- RAS signal: address-query paths should tolerate the missing address callback for this backend.
