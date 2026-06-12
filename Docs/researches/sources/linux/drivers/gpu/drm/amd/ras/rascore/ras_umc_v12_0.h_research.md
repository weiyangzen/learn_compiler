# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_umc_v12_0.h

## Purpose
This header defines AMD UMC v12.0 RAS address-decoding constants and helpers. Its main job is to describe how MCA error-address fields, SOC physical-address fields, bank/channel hashing, and ACA IPID fields map into the bad-page retirement and RAS record path.

## Important APIs/data structures
Important exported symbols are `ras_umc_func_v12_0`, `ras_umc_get_badpage_count()`, and `ras_umc_get_badpage_record()`. The file is mostly macro data: MCA address masks, UMC/channel instance counts, normalized-address to physical-address fanout, SOC PA field extractors/constructors, bank and channel hash helpers, IPID decoders, bad-column masking, and bad-page loop constants.

## Control flow
There is no executable control flow in this header. Consumers include it to translate hardware-provided MCA/IPID values into die/socket/AID/channel/UMC instance and candidate physical pages. Hash macros mutate or synthesize address bits before the caller records or retires pages.

## Dependencies
The file includes `ras.h` and relies on kernel integer types, `REG_GET_FIELD`, and AMD RAS core structures. It is tightly coupled to UMC v12.0 hardware layout and MCA/ACA register naming.

## Integration points
The declarations connect this versioned UMC helper set to the common RAS core. Address macros feed page retirement, bad-page enumeration, and user-visible RAS records.

## Risks
Bit positions are hardware contracts; a wrong shift silently produces incorrect page retirement. Hash macros both inspect and rewrite PA channel bits, so caller ordering matters. Large constants such as `SOCKET_LFB_SIZE` and maximum AID/socket counts encode topology assumptions.

## Test/build signals
Build coverage comes from AMDGPU RAS configurations that compile UMC v12.0 support. Useful runtime signals are corrected/uncorrected memory error records, bad-page counts, and whether retired pages map to expected socket/die/channel topology.
