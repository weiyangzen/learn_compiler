# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v8_10.c

## Purpose
`umc_v8_10.c` implements UMC 8.10 RAS support. It handles CE/UE status queries, counter initialization/reset, channel-index mappings for multiple topologies, normal-address to physical-address swizzle conversion, ECC-info-table queries, poison-mode reporting, and the exported `umc_v8_10_ras` backend.

## Important APIs/Data Structures
- `channelnum_map_colbit` and `umc_v8_10_channelnum_map_colbit_table` map total channel count to the column bit used in swizzle conversion.
- `umc_v8_10_channel_idx_tbl` and `_ext0` define topology-specific channel ordering.
- `get_umc_v8_10_reg_offset()` computes node/UMC/channel register offsets.
- `umc_v8_10_swizzle_mode_na_to_pa()` maps normalized UMC addresses to SOC physical addresses.
- `umc_v8_10_convert_error_address()` masks low address bits, expands C5/C6 possibilities, maps each NA candidate to PA, and fills RAS records.
- Direct query callbacks read MCA status registers and clear GECC counters.
- ECC-info callbacks read cached firmware-populated CE counts, MCA status, and MCA addresses.
- `umc_v8_10_ras` exports hardware ops, counter init, poison mode, and ECC-info callbacks.

## Control Flow
Direct count queries iterate all UMC channels, classify `MCUMC_STATUS` as CE or UE/deferred/fatal, accumulate counts, and clear counters. Direct address queries read status, skip empty status, clear status if address reporting is off, require valid address and UECC bits, read `MCUMC_ADDRT0`, and call the converter.

The converter finds the logical channel index, clears low insignificant bits using `AddrLsb`, clears two NA column bits, loops four column possibilities, maps each candidate through swizzle mode, logs the PA, and fills a RAS error record. ECC-info query flow follows the same count/address semantics but uses `ras->umc_ecc.ecc[]` snapshots rather than live MMIO.

## Dependencies
The file depends on AMDGPU RAS/UMC helpers, generated UMC 8.10 register headers, channel topology fields in `adev->umc`, memory-half-use data in `adev->gmc`, and swizzle macros from the header. Register access uses PCI MMIO helpers.

## Integration Points
GMC setup installs `umc_v8_10_ras` and a matching channel index table. Generic RAS paths call the hardware ops and `err_cnt_init`. Firmware-assisted RAS can call ECC-info count/address callbacks.

## Risks
- Swizzle conversion supports only channel counts listed in `umc_v8_10_channelnum_map_colbit_table`; unsupported counts fail address mapping.
- `UMC_V8_10_TOTAL_CHANNEL_NUM(adev)` subtracts disabled memory halves, so stale `m_half_use` data affects address conversion.
- Address queries require `AddrV` and `UECC`; other severe status bits may count as UE without generating addresses.
- Poison mode is forced true because the GECC control register is not host-accessible.

## Test/Build Signals
- Build signal: UMC 8.10 generated register names and header swizzle macros must resolve.
- Runtime signal: injected CE/UE status should update counters and clear after query.
- Address signal: UE with valid address should generate four PA candidates or log a mapping failure for unsupported topology.
- ECC-info signal: cached CE counts and MCA status should produce the same aggregate RAS counts as direct status for equivalent inputs.
