# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_4_2_offset.h

## Purpose

`hdp_4_4_2_offset.h` defines register offsets for the HDP 4.4.2 hardware block. The documented address block is `aid_hdp_hdpdec`, with base address `0x3c80`. The file is a compile-time register map, not executable code.

Its main role is to let HDP 4.4.2-specific driver code refer to registers by stable symbolic names while register access helpers handle address calculation. Compared with HDP 4.0, this version changes the macro prefix to `regHDP_*`, adds surface flag registers, uses `HDP_MEM_POWER_CTRL`, and splits GPU IOV violation reporting across two registers.

## Important APIs/Data Structures

There are no C APIs in the function or type sense. The important API is the macro namespace:

- Include guard: `_hdp_4_4_2_OFFSET_HEADER`.
- Register offset macros with the `regHDP_*` prefix.
- Matching `regHDP_*_BASE_IDX` macros, all set to `0`.

Important register groups include:

- MMHUB level and unit ID registers: `regHDP_MMHUB_TLVL` and `regHDP_MMHUB_UNITID`.
- Nonsurface aperture registers: `regHDP_NONSURFACE_BASE`, `regHDP_NONSURFACE_INFO`, and `regHDP_NONSURFACE_BASE_HI`.
- Surface and nonsurface flag registers: `regHDP_SURFACE_WRITE_FLAGS`, `regHDP_SURFACE_READ_FLAGS`, their clear registers, `regHDP_NONSURF_FLAGS`, and `regHDP_NONSURF_FLAGS_CLR`.
- Core host path/status/control registers: `regHDP_HOST_PATH_CNTL`, `regHDP_SW_SEMAPHORE`, `regHDP_DEBUG0`, `regHDP_LAST_SURFACE_HIT`, `regHDP_OUTSTANDING_REQ`, `regHDP_MISC_CNTL`, `regHDP_MEM_POWER_CTRL`, `regHDP_MMHUB_CNTL`, `regHDP_EDC_CNT`, `regHDP_VERSION`, and `regHDP_CLK_CNTL`.
- MEMIO registers: `regHDP_MEMIO_CNTL`, `regHDP_MEMIO_ADDR`, `regHDP_MEMIO_STATUS`, `regHDP_MEMIO_WR_DATA`, and `regHDP_MEMIO_RD_DATA`.
- XDP direct, flush, P2P, mailbox, status, and error registers from `regHDP_XDP_DIRECT2HDP_FIRST` through `regHDP_XDP_MMHUB_ERROR`.

Notably, `regHDP_READ_CACHE_INVALIDATE` is not present in this offset map, while it appears in the HDP 4.0 and HDP 5.0.0 maps.

## Control Flow

The header has no runtime control flow. The include guard prevents duplicate definitions.

The external control flow is determined by consumers: initialization, flush, P2P, MEMIO, or diagnostic code selects a `regHDP_*` macro and uses it with register access helpers. This header only provides the numeric offset and base index.

## Dependencies

There are no local includes. The file depends on preprocessor usage and the surrounding AMDGPU register access infrastructure knowing how to consume `regHDP_*` and `*_BASE_IDX` macros.

The expected bitfield companion is `hdp_4_4_2_sh_mask.h`, which defines shifts and masks for the same register names.

## Integration Points

The `regHDP_*` prefix is the most visible integration point. Code written for older `mmHDP_*` headers cannot include this file as a transparent replacement unless compatibility aliases or version-specific access paths are present elsewhere.

Functional integration areas include:

- Surface/nonsurface tracking through the flag and clear registers at `0x00c4` through `0x00c9`.
- Host path and cache-related setup through `regHDP_HOST_PATH_CNTL` and `regHDP_MISC_CNTL`.
- Memory power management through `regHDP_MEM_POWER_CTRL`.
- MEMIO operations through the `regHDP_MEMIO_*` block.
- XDP direct-to-HDP flush and P2P setup through `regHDP_XDP_D2H_FLUSH`, `regHDP_XDP_D2H_BAR_UPDATE`, mailbox address registers, P2P BAR registers, and BAR high-address packing.
- Diagnostics through `regHDP_XDP_GPU_IOV_VIOLATION_LOG`, `regHDP_XDP_GPU_IOV_VIOLATION_LOG2`, and `regHDP_XDP_MMHUB_ERROR`.

## Risks

- Mixing `regHDP_*` offsets with code expecting `mmHDP_*` names will fail at compile time or require explicit version dispatch.
- The absence of `HDP_READ_CACHE_INVALIDATE` in this file means shared cache code must use version-appropriate mechanisms rather than assuming a universal invalidate register.
- The addition of `regHDP_XDP_GPU_IOV_VIOLATION_LOG2` shifts `regHDP_XDP_MMHUB_ERROR` to offset `0x014a`; HDP 4.0 has `HDP_XDP_MMHUB_ERROR` at `0x0149`.
- Surface flag registers are present here but not in HDP 4.0, so common code must guard their use.
- Offset constants are hardware ABI. Manual changes without regenerating from the hardware source can break device programming.

## Test/Build Signals

Build validation should ensure HDP 4.4.2 users resolve `regHDP_*` symbols and do not accidentally reference missing `mmHDP_*` or `regHDP_READ_CACHE_INVALIDATE` macros.

Runtime signals on matching hardware include clean initialization, stable HDP memory power behavior, successful MEMIO operations, no unexpected surface/nonsurface flag behavior, completed XDP flushes, and correctly decoded IOV/MMHUB error logs using the split violation-log registers.
