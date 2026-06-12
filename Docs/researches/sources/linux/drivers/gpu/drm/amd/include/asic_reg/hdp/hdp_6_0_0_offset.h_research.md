# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_6_0_0_offset.h

## Purpose
This generated AMDGPU register header defines HDP 6.0.0 register offsets for the `hdp_hdpdec` address block. The block comment records a base address of `0x3c80`, while each `regHDP_*` macro supplies a register offset and each `regHDP_*_BASE_IDX` macro selects base index `0`.

## Important APIs/Data Structures
- Non-surface aperture registers: `regHDP_NONSURFACE_BASE`, `regHDP_NONSURFACE_INFO`, and `regHDP_NONSURFACE_BASE_HI`.
- Surface/non-surface flag registers and clear registers: `regHDP_SURFACE_WRITE_FLAGS`, `regHDP_SURFACE_READ_FLAGS`, `regHDP_SURFACE_WRITE_FLAGS_CLR`, `regHDP_SURFACE_READ_FLAGS_CLR`, `regHDP_NONSURF_FLAGS`, and `regHDP_NONSURF_FLAGS_CLR`.
- Host and status registers: `regHDP_HOST_PATH_CNTL`, `regHDP_SW_SEMAPHORE`, `regHDP_DEBUG0`, `regHDP_LAST_SURFACE_HIT`, `regHDP_OUTSTANDING_REQ`, `regHDP_MISC_CNTL`, `regHDP_MEM_POWER_CTRL`, `regHDP_MMHUB_CNTL`, `regHDP_VERSION`, and `regHDP_CLK_CNTL`.
- MEMIO indirect transaction registers: `regHDP_MEMIO_CNTL`, `regHDP_MEMIO_ADDR`, `regHDP_MEMIO_STATUS`, `regHDP_MEMIO_WR_DATA`, and `regHDP_MEMIO_RD_DATA`.
- XDP direct-to-HDP region from `regHDP_XDP_DIRECT2HDP_FIRST` through `regHDP_XDP_DIRECT2HDP_LAST`, including the flush and BAR-update slots plus reserved slots.
- XDP P2P, mailbox, memory-client, host, IPH, BAR, flush-status, busy, sticky, check, high-BAR-address, framebuffer-location, and MMHUB-error registers.

## Control Flow
The header provides symbolic addresses for register-access control flow in external driver code. Callers combine these offsets with the HDP base and base index, then read, write, or poll registers in hardware-specific sequences. Common flows include configuring the non-surface aperture, setting host-path behavior, launching MEMIO operations, programming XDP/P2P BAR mappings, requesting direct-to-HDP flushes, and polling busy or error registers.

## Dependencies
The offsets depend on the HDP 6.0.0 hardware register layout and are normally consumed with `hdp_6_0_0_sh_mask.h`, which defines the field packing for these addresses. The file has no includes or runtime dependencies; it relies on AMDGPU MMIO helpers and generated register-access conventions outside this file.

## Integration Points
- ASIC tables and initialization code that include HDP 6.0.0 register definitions.
- Register read/write helpers that accept `regHDP_*` and `regHDP_*_BASE_IDX` values.
- Host-data-path configuration paths for write combining, semaphore, and debug/status registers.
- XDP flush and P2P programming paths that use the contiguous direct-to-HDP and BAR ranges.
- Error reporting and diagnostics that sample `regHDP_XDP_BUSY_STS`, `regHDP_XDP_STICKY`, and `regHDP_XDP_MMHUB_ERROR`.

## Risks
- Offset values are hardware ABI constants; an incorrect value can redirect MMIO to a different register.
- HDP 6.0.0 lacks some HDP 7.0.0 offsets and places some common registers at different offsets, so version mixing is a high-risk integration error.
- Reserved direct-to-HDP offsets are named and addressable, but external code should not infer stable programmable behavior from reserved slots.
- Offset macros alone do not describe field widths or write semantics; callers must use the matching mask header and hardware documentation.

## Test/Build Signals
Build success confirms that expected `regHDP_*` symbols are present for HDP 6.0.0 users. Runtime signals include clean ASIC initialization, correct register dumps at base `0x3c80`, functioning MEMIO reads/writes, XDP flush completion, and absence of unexpected MMHUB or busy-status errors during host-path and P2P traffic.
