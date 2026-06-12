# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_7.h

## Purpose
This header defines UMC 6.7 topology, counter constants, address-conversion bit positions, channel-hash helpers, exported channel tables, the `umc_v6_7_ras` backend, and the address conversion function prototype.

## Important APIs/Data Structures
- Topology constants define four UMC instances, eight channels per instance, and total channel count.
- `UMC_V6_7_NA_MAP_PA_NUM` and `UMC_V6_7_BAD_PAGE_NUM_PER_CHANNEL` define bad-page expansion size.
- PA bit constants identify channel, column, and R14 positions used in address conversion.
- `CHANNEL_HASH(channel_idx, pa)` computes hashed channel bit input from channel index and DF hash-status controls.
- `SET_CHANNEL_HASH(channel_idx, pa)` updates PA bit 12 with the computed hash.
- `umc_v6_7_channel_idx_tbl_first` and `_second` are extern channel remapping tables.
- `umc_v6_7_convert_error_address()` is exported for address conversion.

## Control Flow
The header has no standalone control flow. Its macros are evaluated in address-conversion paths to mutate a physical address candidate before records are filled.

## Dependencies
It includes `soc15_common.h` and `amdgpu.h`. The hash macros assume an `adev` variable is in scope, which is a hidden dependency on call-site naming.

## Integration Points
The implementation file uses the constants and macros directly. Device setup can select one of the two channel index tables and install `umc_v6_7_ras` as the active UMC RAS backend.

## Risks
- `CHANNEL_HASH` references `adev` implicitly rather than taking it as a macro parameter, making call-site context fragile.
- Incorrect hash-status flags or bit constants produce wrong retired physical pages.
- The header's topology constants must match whichever channel table is installed.

## Test/Build Signals
- Build signal: any use of `SET_CHANNEL_HASH` must occur where `adev` is in scope.
- Runtime signal: physical addresses printed or retired for known injections should match DF hash configuration.
