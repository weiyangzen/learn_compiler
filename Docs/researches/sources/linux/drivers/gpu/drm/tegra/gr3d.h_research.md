# Research: sources/linux/drivers/gpu/drm/tegra/gr3d.h

## Purpose
`gr3d.h` defines GR3D register offsets that carry GPU memory addresses and the register-count bound used by the 3D engine firewall bitmap.

## Important APIs/data structures
The file provides address-generating macros for indexed attributes, texture addresses, global surface addresses, spill surfaces, overlay surfaces, sampler surfaces, plus fixed registers such as `GR3D_IDX_INDEX_BASE`, `GR3D_QR_ZTAG_ADDR`, `GR3D_QR_CTAG_ADDR`, `GR3D_QR_CZ_ADDR`, and `GR3D_DW_MEMORY_OUTPUT_ADDRESS`. `GR3D_NUM_REGS` defines the bitmap size.

## Control flow
There is no executable control flow. `gr3d.c` uses these constants to initialize `gr3d->addr_regs` during probe, and later `gr3d_is_addr_reg()` checks submitted command offsets against that bitmap.

## Dependencies
This header depends on the Tegra GR3D host1x class register layout. It is local to `gr3d.c` but affects submit validation through the client callback consumed by `firewall.c`.

## Integration points
The constants are the policy bridge between GR3D hardware programming and the generic command-stream firewall. They determine which command payloads must be mapped BO IOVA values before `tegra_drm_submit` can execute the job.

## Risks
Because the register list encodes a security boundary, omissions can permit unchecked DMA addresses in userspace command streams. Incorrect offsets can reject valid command streams or fail to protect real address registers. `GR3D_NUM_REGS` must cover the highest possible macro expansion.

## Test/build signals
Build validation comes from `gr3d.c` inclusion. Runtime testing should exercise address writes across attribute, texture, and global surface families with valid and invalid mappings to verify firewall behavior.
