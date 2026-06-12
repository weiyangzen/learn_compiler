# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_7.c

## Purpose
`umc_v6_7.c` implements UMC 6.7 RAS support. It provides channel remapping tables, direct-register and ECC-info-table paths for CE/UE queries, bad-page address conversion with hashed channel bits and R14 expansion, poison-mode detection, and the exported `umc_v6_7_ras` backend.

## Important APIs/Data Structures
- `umc_v6_7_channel_idx_tbl_first` and `_second` encode alternate UMC/channel to logical channel mappings.
- `get_umc_v6_7_reg_offset()` remaps logical UMC/channel pairs into non-linear register offsets.
- `umc_v6_7_query_error_status_helper()` logs MCA status, IPID, SYND, and MISC0 details.
- `umc_v6_7_convert_error_address()` converts UMC error addresses to physical retired pages, applies channel hash bits, expands C2-C4 possibilities, and toggles R14.
- Direct paths query ECC counters and MCA status through registers.
- ECC-info paths query cached `ras->umc_ecc.ecc[]` status and addresses.
- `umc_v6_7_query_ras_poison_mode()` reads `UCFatalEn` to infer poison/fatal behavior.
- `umc_v6_7_ras` exports hardware ops, poison mode, and ECC-info query hooks.

## Control Flow
Direct count queries loop all channels with `amdgpu_umc_loop_channels()`, read lower and higher chip counters, add SRAM CE status, detect UE/deferred/fatal status, then reset counters. Direct address queries read channel status, optionally clear status when address reporting is disabled, and convert UE addresses into all retired-page candidates before clearing status.

ECC-info count and address queries loop channels but read from the RAS ECC info table instead of live registers. CE address logging is optional via `record_ce_addr_supported`. Address conversion generates multiple candidate physical pages by clearing the column bits, iterating eight column combinations, then emitting both original and R14-flipped pages.

## Dependencies
This file depends on AMDGPU RAS/UMC helpers, generated UMC 6.7 register headers, `amdgpu_ras_get_context()`, `amdgpu_umc_loop_channels()`, and address macros from common UMC code. Channel hashing uses `adev->df.hash_status` fields through macros defined in the header.

## Integration Points
`gmc_v9_0.c` can install `umc_v6_7_ras` for matching ASICs. Generic RAS code uses the direct hardware ops, while firmware-assisted paths can use the ECC-info query callbacks. The channel mapping tables are selected by surrounding topology setup.

## Risks
- Register offsets are intentionally non-linear; wrong remapping corrupts all channel reads.
- Channel hash computation depends on DF hash status flags and must match fabric configuration.
- Address conversion intentionally emits many candidates, increasing duplicate-record and retirement-volume pressure.
- Poison-mode detection assumes instance 0 channel 0 represents global fatal/poison policy.
- Typoed helper names using `querry` are stable internally but awkward for maintenance.

## Test/Build Signals
- Build signal: generated UMC 6.7 register definitions and DF hash fields must resolve.
- Runtime signal: CE/UE counts should match both direct register and ECC-info paths for injected errors.
- Address signal: UE injection should emit `UMC_V6_7_BAD_PAGE_NUM_PER_CHANNEL` page candidates per affected channel.
- Poison-mode signal: toggling `UCFatalEn` should change the boolean returned by the RAS poison-mode hook.
