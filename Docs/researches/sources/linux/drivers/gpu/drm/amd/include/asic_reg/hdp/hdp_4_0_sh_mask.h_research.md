# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_0_sh_mask.h

## Purpose

`hdp_4_0_sh_mask.h` defines bitfield shift and mask macros for the HDP 4.0 register map. It complements `hdp_4_0_offset.h`: the offset header identifies the register address, while this file identifies the bit layout inside each register.

The file is used by driver code that needs to construct, update, or decode HDP register values without hard-coding bit positions. It covers host path control, cache invalidation, MEMIO command/status, XDP direct-to-HDP flushes, peer-to-peer BAR/mailbox setup, busy/sticky status, GPU IOV logging, and MMHUB error reporting.

## Important APIs/Data Structures

There are no functions or data structures. The public surface is the preprocessor macro set:

- Include guard: `_hdp_4_0_SH_MASK_HEADER`.
- Shift macros in the form `REGISTER__FIELD__SHIFT`.
- Mask macros in the form `REGISTER__FIELD_MASK`.

Important register field groups include:

- `HDP_MMHUB_TLVL`: HDP and XDP read/write traffic levels plus XDP mailbox write level. In HDP 4.0 these fields use 3-bit masks such as `0x00000007L`, `0x00000070L`, and `0x00070000L`.
- `HDP_MMHUB_UNITID`: unit IDs for HDP, XDP, and XDP mailbox.
- `HDP_NONSURFACE_*`: nonsurface base address low/high fields plus swap and VMID fields.
- `HDP_HOST_PATH_CNTL`: write/read stall timers, write-combine controls, all-surfaces disable, write-through cache disable, and linear read cache disable.
- `HDP_READ_CACHE_INVALIDATE` and `HDP_MISC_CNTL`: cache invalidation and broader host data path behavior, including outstanding write count, multiple reads, simultaneous read/write enable, read buffer watermark, FED enable, MMHUB burst controls, cacheline invalidation, and adaptive/variable cacheline size bits.
- `HDP_MEM_POWER_LS`, `HDP_MMHUB_CNTL`, `HDP_EDC_CNT`, `HDP_VERSION`, and `HDP_CLK_CNTL`: memory light-sleep control, MMHUB attributes, error-detection counters, version fields, and clock override fields.
- `HDP_MEMIO_*`: fields for issuing MEMIO read/write commands, byte enables, VF/VFID targeting, status, and data payloads.
- `HDP_XDP_*`: direct-to-HDP flush fields, BAR update fields, reserved register masks, P2P mailbox address fields, host/MC configuration, FIFO overrides, P2P BAR entries, flush counters, busy/sticky status, BAR high address packing, framebuffer location, GPU IOV violation decoding, and MMHUB response/nack error bits.

## Control Flow

This file has no executable control flow. The include guard is the only preprocessor condition.

External control flow usually follows this pattern:

1. Read a register using an offset from `hdp_4_0_offset.h`.
2. Extract fields using this file's masks and shifts.
3. Compose new values by shifting field values into position and applying masks.
4. Write the register back through AMDGPU register access helpers.

## Dependencies

The header has no include dependencies. It depends on consumers using compatible register names from the HDP 4.0 offset header.

The macros are plain integer constants, many with an `L` suffix. Consumers must use integer types wide enough for 32-bit register values and must preserve reserved bits when modifying partial fields.

## Integration Points

This mask header integrates with HDP 4.0 driver code in several areas:

- Cache and coherency management through `HDP_HOST_PATH_CNTL`, `HDP_READ_CACHE_INVALIDATE`, and `HDP_MISC_CNTL`.
- Power and clock programming through `HDP_MEM_POWER_LS` and `HDP_CLK_CNTL`.
- Host-directed memory operations through the `HDP_MEMIO_*` command and status fields.
- Peer-to-peer access and mailbox setup through `HDP_XDP_P2P_BAR_CFG`, `HDP_XDP_P2P_MBX_OFFSET`, `HDP_XDP_P2P_MBX_ADDR*`, `HDP_XDP_P2P_BAR*`, and `HDP_XDP_BARS_ADDR_39_36`.
- Error and status handling through `HDP_XDP_BUSY_STS`, `HDP_XDP_STICKY`, `HDP_XDP_GPU_IOV_VIOLATION_LOG`, and `HDP_XDP_MMHUB_ERROR`.

It should be paired with the HDP 4.0 offset header, not newer HDP versions whose fields are widened, removed, or renamed.

## Risks

- Field widths are version-specific. For example, `HDP_MMHUB_TLVL` uses 3-bit traffic-level fields here, while HDP 4.4.2 widens these to 4-bit fields.
- Some fields disappear or move in later versions. Code that assumes `HDP_MEM_POWER_LS` or `HDP_READ_CACHE_INVALIDATE` exists may not compile or may behave incorrectly against other generated headers.
- Reserved fields such as `HDP_XDP_D2H_RSVD_*__RESERVED_MASK` are defined as full-width masks. Their presence does not mean the fields are safe to program.
- Write-one-to-clear semantics are implied by names such as `STICKY_W1C`; careless read/modify/write can clear latched errors unexpectedly.
- Cache, flush, and MMHUB fields can affect coherency and ordering. Incorrect use may result in stale CPU/GPU views of memory or incomplete flushes.

## Test/Build Signals

Build signals include successful compilation of HDP 4.0 consumers using both `*_SHIFT` and `*_MASK` symbols with no missing macro errors. Static checks should confirm that field definitions match the corresponding offset header's register set.

Runtime signals on matching hardware include:

- Cache invalidation and flush paths complete without busy-status timeouts.
- MEMIO transactions report expected `MEMIO_WR_STATUS` or `MEMIO_RD_STATUS` without error bits.
- No unexpected sticky, MMHUB error, or GPU IOV violation bits appear during normal initialization.
- P2P BAR and mailbox configuration produces valid addresses without touching reserved `D2H_RSVD` registers.
