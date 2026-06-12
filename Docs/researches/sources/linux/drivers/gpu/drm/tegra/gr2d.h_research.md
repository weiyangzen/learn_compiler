# Research: sources/linux/drivers/gpu/drm/tegra/gr2d.h

## Purpose
`gr2d.h` defines the GR2D register offsets that are treated as memory address registers by the 2D engine driver and its command-stream firewall.

## Important APIs/data structures
The file contains macros for base address registers such as `GR2D_UA_BASE_ADDR`, `GR2D_DSTA_BASE_ADDR`, `GR2D_SRCA_BASE_ADDR`, `GR2D_PATBASE_ADDR`, and the single-buffer variants ending in `_SB`. `GR2D_NUM_REGS` defines the bitmap size used by `gr2d.c`.

## Control flow
No executable control flow is present. During `gr2d_probe()`, `gr2d.c` iterates a static list of these macros and sets bits in `gr2d->addr_regs`. During submit validation, `gr2d_is_addr_reg()` checks offsets against this bitmap.

## Dependencies
This header is local to the Tegra DRM GR2D implementation. It depends on the hardware class register map matching the offsets used by host1x command streams.

## Integration points
`firewall.c` uses the GR2D client's `is_addr_reg()` callback to decide whether payload words must be validated against mapped BO IOVA ranges. The constants here are the source of that policy for GR2D and GR2D single-buffer classes.

## Risks
If this list omits an address-bearing register, userspace could submit unchecked addresses. If it marks a non-address register as an address register, valid command streams can be rejected. `GR2D_NUM_REGS` must remain greater than every tracked offset.

## Test/build signals
Build validation is simple inclusion from `gr2d.c`. Runtime validation requires command stream tests that write each listed address register with mapped and unmapped IOVA values and confirm that the firewall accepts or rejects them correctly.
