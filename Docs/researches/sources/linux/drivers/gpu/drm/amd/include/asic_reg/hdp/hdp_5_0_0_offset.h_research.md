# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_0_0_offset.h

## Purpose

`hdp_5_0_0_offset.h` provides the HDP 5.0.0 register offset map for the `hdp_hdpdec` address block at base address `0x3c80`. It is a generated-style C preprocessor header consumed by AMD GPU driver code.

The header maps `mmHDP_*` names to numeric offsets and provides a `*_BASE_IDX` companion macro for each register. It keeps the older `mmHDP_*` prefix while using a register set closer to newer HDP generations: surface flag registers are present, memory power is represented by `HDP_MEM_POWER_CTRL`, and GPU IOV violation logging is split across two registers.

## Important APIs/Data Structures

There are no runtime APIs. Important compile-time macros include:

- Include guard: `_hdp_5_0_0_OFFSET_HEADER`.
- Offset macros prefixed with `mmHDP_*`.
- Base index macros with value `0`.

Major register groups:

- MMHUB traffic and unit ID: `mmHDP_MMHUB_TLVL`, `mmHDP_MMHUB_UNITID`.
- Nonsurface base and info: `mmHDP_NONSURFACE_BASE`, `mmHDP_NONSURFACE_INFO`, `mmHDP_NONSURFACE_BASE_HI`.
- Surface and nonsurface flag state: `mmHDP_SURFACE_WRITE_FLAGS`, `mmHDP_SURFACE_READ_FLAGS`, clear registers, `mmHDP_NONSURF_FLAGS`, and `mmHDP_NONSURF_FLAGS_CLR`.
- Host path and control/status: `mmHDP_HOST_PATH_CNTL`, `mmHDP_SW_SEMAPHORE`, `mmHDP_LAST_SURFACE_HIT`, `mmHDP_READ_CACHE_INVALIDATE`, `mmHDP_OUTSTANDING_REQ`, `mmHDP_MISC_CNTL`, `mmHDP_MEM_POWER_CTRL`, `mmHDP_MMHUB_CNTL`, `mmHDP_EDC_CNT`, `mmHDP_VERSION`, and `mmHDP_CLK_CNTL`.
- MEMIO command/status/data registers at `0x00f6` through `0x00fa`.
- XDP direct-to-HDP, flush, P2P, mailbox, BAR, busy, sticky, framebuffer, IOV, and MMHUB error registers from `0x0100` through `0x014a`.

`mmHDP_DEBUG0` is not present in this HDP 5.0.0 offset header, unlike HDP 4.0 and some later `regHDP_*` maps.

## Control Flow

This header has no runtime control flow. The include guard is the only conditional structure.

At runtime, external driver code chooses a register access path and supplies these offset macros to MMIO helpers. The header itself does not sequence initialization, flushes, or error handling.

## Dependencies

The file has no `#include` directives. It depends on the AMDGPU register access infrastructure and compatible consumers of `mmHDP_*` symbols.

The field-level companion in this work item is `hdp_5_0_0_sh_mask.h`.

## Integration Points

Important integration points are:

- Shared HDP code that still expects `mmHDP_*` names can use this header more directly than later `regHDP_*` offset headers.
- Cache control can refer to `mmHDP_READ_CACHE_INVALIDATE`, which is present here but absent from the HDP 4.4.2 and HDP 5.2.1 offset maps in this work item.
- Surface/nonsurface tracking can use the surface flag registers added relative to HDP 4.0.
- Power management must use `mmHDP_MEM_POWER_CTRL`, not the older `HDP_MEM_POWER_LS` concept.
- GPU IOV diagnostics must account for both `mmHDP_XDP_GPU_IOV_VIOLATION_LOG` and `mmHDP_XDP_GPU_IOV_VIOLATION_LOG2`.

## Risks

- Macro prefix does not uniquely identify the register generation: HDP 5.0.0 uses `mmHDP_*`, while HDP 4.4.2 and 5.2.1 use `regHDP_*`. Version dispatch must be explicit.
- `mmHDP_XDP_MMHUB_ERROR` is at offset `0x014a` because `GPU_IOV_VIOLATION_LOG2` occupies `0x0149`; using HDP 4.0 assumptions would read the wrong register.
- The absence of `mmHDP_DEBUG0` means shared debug code must guard that register by generation.
- Offset constants must match silicon. Incorrect edits can break cache, MEMIO, or P2P behavior at a low level.
- Reserved XDP direct-to-HDP slots are named but should not be programmed without hardware guidance.

## Test/Build Signals

Build signals include successful compilation of HDP 5.0.0 consumers and no unresolved references to registers omitted from this map, such as `mmHDP_DEBUG0`.

Runtime or integration signals include:

- HDP initialization reaches a stable version/clock/power state.
- `mmHDP_READ_CACHE_INVALIDATE` and XDP flush paths complete without busy timeouts.
- Surface and nonsurface flags reflect expected access events.
- MEMIO operations report clean status.
- IOV and MMHUB diagnostic reads use the two-register violation-log layout.
