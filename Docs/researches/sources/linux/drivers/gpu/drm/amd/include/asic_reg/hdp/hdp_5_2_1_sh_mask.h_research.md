# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_2_1_sh_mask.h

## Purpose
This generated AMDGPU register header defines bit shifts and masks for the HDP 5.2.1 `hdp_hdpdec` register block. It does not implement logic; it is a compile-time register-field contract used by driver code that packs or extracts HDP/MMHUB, host-data-path, MEMIO, XDP flush, peer-to-peer BAR, and error-status fields.

## Important APIs/Data Structures
- `HDP_MMHUB_TLVL__*` and `HDP_MMHUB_UNITID__*` describe traffic-level and unit-id fields for HDP, XDP, and XDP mailbox requests.
- `HDP_NONSURFACE_BASE`, `HDP_NONSURFACE_INFO`, and `HDP_NONSURFACE_BASE_HI` fields encode non-surface aperture address bits, swap mode, and VMID.
- Surface and non-surface flag registers expose write/read flag bits and matching clear bits.
- `HDP_HOST_PATH_CNTL`, `HDP_MISC_CNTL`, `HDP_MEM_POWER_CTRL`, `HDP_MMHUB_CNTL`, and `HDP_CLK_CNTL` provide masks for write-combine behavior, stall timers, read/write policy, NACK/FED handling, memory power controls, MMHUB request attributes, and clock overrides.
- `HDP_MEMIO_CNTL`, `HDP_MEMIO_ADDR`, `HDP_MEMIO_STATUS`, `HDP_MEMIO_WR_DATA`, and `HDP_MEMIO_RD_DATA` define an indirect memory-I/O transaction interface.
- `HDP_XDP_D2H_FLUSH`, `HDP_XDP_D2H_BAR_UPDATE`, `HDP_XDP_P2P_*`, `HDP_XDP_HDP_*_CFG`, `HDP_XDP_HST_CFG`, and `HDP_XDP_HDP_IPH_CFG` define XDP direct-to-HDP flush, mailbox, memory-client, host, and peer-to-peer BAR fields.
- `HDP_XDP_BUSY_STS`, `HDP_XDP_STICKY`, `HDP_XDP_CHKN`, `HDP_XDP_BARS_ADDR_39_36`, `HDP_XDP_MC_VM_FB_LOCATION_BASE`, and `HDP_XDP_MMHUB_ERROR` expose status, sticky, BAR-address high bits, framebuffer-base, and MMHUB error bitfields.

## Control Flow
The file participates in control flow only through preprocessor expansion. Driver code reads a 32-bit register, uses the `*_MASK` and `*_SHIFT` macros to isolate or compose a field, then writes the packed register value through the companion register-offset definitions. A typical sequence is to configure non-surface aperture and host-path behavior, issue MEMIO or XDP flush operations, then poll status bits such as MEMIO status, outstanding request counts, XDP busy bits, sticky bits, or MMHUB error flags.

## Dependencies
This header has no C includes and depends on its include guard, `_hdp_5_2_1_SH_MASK_HEADER`, to prevent duplicate macro definitions. It is meaningful only when paired with the matching HDP 5.2.1 offset map and AMDGPU register-access helpers that know the HDP base address. Its field names assume the generated register naming convention used throughout `drivers/gpu/drm/amd/include/asic_reg`.

## Integration Points
- ASIC-specific AMDGPU initialization and register programming for HDP 5.2.1 hardware.
- Host path and write-combine setup paths that update `HDP_HOST_PATH_CNTL` and XDP host configuration fields.
- VM/aperture setup that programs non-surface base, VMID, swap, BAR, and framebuffer-location fields.
- Flush and synchronization paths that use XDP direct-to-HDP registers and status polling.
- Debug, error handling, and register dump paths that decode `HDP_XDP_BUSY_STS`, sticky status, and MMHUB error fields.

## Risks
- This header defines raw hardware ABI values; any incorrect mask or shift can silently program the wrong register bits.
- It is easy to mix masks from another HDP version because many names are shared across versions while individual fields differ.
- Multi-bit fields require callers to shift values into place and clamp values to the field width; the macros do not validate input ranges.
- Some registers expose write-one-to-clear or status semantics, so using masks without respecting register behavior can clear or preserve the wrong state.
- The many reserved XDP direct-to-HDP slots should not be treated as programmable fields merely because they have full-width reserved masks.

## Test/Build Signals
Compilation of AMDGPU code using this header is the first signal that macro names still match callers. Runtime signals include successful HDP initialization on HDP 5.2.1 ASICs, correct non-surface and P2P BAR programming, MEMIO transactions completing without status errors, XDP flushes draining, and register dumps decoding busy, sticky, and MMHUB error state consistently.
