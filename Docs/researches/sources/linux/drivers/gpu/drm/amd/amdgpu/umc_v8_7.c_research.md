# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v8_7.c

## Purpose
`umc_v8_7.c` implements UMC 8.7 RAS support for Sienna-style hardware. It provides channel mapping, CE/UE counter queries, UE address conversion, ECC-info-table query paths, counter clearing/initialization, and the exported `umc_v8_7_ras` backend.

## Important APIs/Data Structures
- `umc_v8_7_channel_idx_tbl` maps eight UMC instances and two channels each to logical memory channels.
- `get_umc_v8_7_reg_offset()` computes register offsets from UMC and channel instance.
- Direct count helpers read lower/higher GECC counters and MCA status.
- ECC-info count helpers classify cached `ras->umc_ecc.ecc[]` status entries.
- `umc_v8_7_convert_error_address()` maps UMC error address to a retired physical page with 4KB block, 256B channel block, and offset pieces.
- Direct and ECC-info address query paths fill RAS error records for valid UECC entries.
- `umc_v8_7_ras` exports hardware ops, counter init, and ECC-info callbacks.

## Control Flow
Direct count queries loop all UMC/channel pairs, read and accumulate lower/higher chip GECC counts, add SRAM CE status, count UE/deferred/fatal MCA status, then clear counters. Direct address queries loop channels, read MCA status, clear status if address reporting is disabled, and for valid UECC entries read `MCUMC_ADDRT0`, mask low LSB bits, convert the address, fill one RAS error record, and clear status.

ECC-info queries loop channels and inspect cached MCA status/address fields instead of live registers. Comments note that DF C-state protection is still TODO for the ECC-info paths.

## Dependencies
The file depends on AMDGPU RAS/UMC helpers, generated UMC 8.7 register headers, RSMU headers included for context, and common address macros such as `ADDR_OF_4KB_BLOCK`. It uses `LOOP_UMC_INST_AND_CH` for topology traversal.

## Integration Points
ASIC/GMC setup installs `umc_v8_7_ras` and the channel index table for supported hardware. Generic RAS invokes direct hardware ops, while firmware-assisted paths invoke ECC-info callbacks.

## Risks
- ECC-info paths explicitly lack DF C-state protection, which the comments identify as pending firmware-interface work.
- Address conversion records a single page per UE and assumes the UMC 8.7 channel interleave mapping.
- Lower/higher chip counter selection must be correct before each GECC read or counts can be attributed incorrectly.
- Typoed helper names using `querry` are internal but reduce discoverability.

## Test/Build Signals
- Build signal: UMC 8.7 generated register definitions and GECC field names must resolve.
- Runtime signal: CE/UE direct queries should report and clear injected counters/status.
- ECC-info signal: cached MCA status should produce expected aggregate counts without live register reads.
- Address signal: UE address injections should fill one retired-page record with the channel index from `umc_v8_7_channel_idx_tbl`.
