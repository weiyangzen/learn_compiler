# Research: sources/linux/drivers/gpu/drm/bridge/megachips-stdpxxxx-ge-b850v3-fw.c

## Purpose
This file implements a board/firmware-specific DRM bridge for the GE B850v3 video pipeline using MegaChips STDP4028 and STDP2690 chips. The hardware/firmware configures the video path automatically; the driver exists to expose a DisplayPort connector/bridge, read EDID from STDP2690, and handle HPD/link interrupts from STDP4028.

## Important APIs/Data Structures
- `struct ge_b850v3_lvds` stores a DRM connector, DRM bridge, and two I2C clients for STDP4028 and STDP2690.
- A single global `ge_b850v3_lvds_ptr` is protected by `ge_b850v3_lvds_dev_mutex` because the two physical chips probe as separate I2C devices but form one logical DRM bridge.
- `ge_b850v3_lvds_funcs` implements attach, detect, and EDID read.
- Two I2C drivers are registered from one module: `stdp4028_ge_b850v3_fw_driver` and `stdp2690_ge_b850v3_fw_driver`.

## Control Flow
Each chip probe calls `ge_b850v3_lvds_init()` to allocate or reuse the shared logical bridge object, stores its I2C client, and only calls `ge_b850v3_register()` once both clients are present. Registration sets bridge ops/type/OF node, registers the bridge, clears pending STDP4028 interrupts, and optionally requests the threaded HPD IRQ.

Attach programs STDP4028 interrupt output behavior and enables hotplug/link-change interrupts. If connector creation is allowed, it creates a DisplayPort connector, attaches helper functions, and connects it to the encoder. EDID reads use `drm_edid_read_custom()` with an I2C block reader on STDP2690. Detection reads the STDP4028 DPTX status register and maps exact connected/disconnected states to DRM connector status.

## Dependencies
- Kernel subsystems: I2C, DRM bridge/connector/EDID/probe helpers, atomic connector helpers, IRQ.
- Requires two compatible I2C devices: `megachips,stdp4028-ge-b850v3-fw` and `megachips,stdp2690-ge-b850v3-fw`.
- Kconfig symbol is `CONFIG_DRM_MEGACHIPS_STDPXXXX_GE_B850V3_FW`; Makefile target is `megachips-stdpxxxx-ge-b850v3-fw.o`.

## Integration Points
- Upstream display controller attaches to one logical DisplayPort bridge even though two I2C devices back it.
- STDP4028 supplies HPD/link state and interrupt source; STDP2690 supplies EDID.
- The driver supports both bridge-level EDID/detect ops and legacy connector creation when requested.

## Risks
- The global singleton design prevents multiple independent instances and makes probe/remove ordering delicate.
- `ge_b850v3_lvds_remove()` removes the bridge only when both clients are present, so partial probe/remove paths rely on the shared pointer state.
- I2C SMBus word accesses do not consistently check return values during interrupt programming.
- EDID block read returns `-1` rather than a specific errno.

## Test/Build Signals
- Build with `CONFIG_DRM_MEGACHIPS_STDPXXXX_GE_B850V3_FW`, I2C, and DRM bridge/connector helpers.
- Probe tests should cover either chip probing first, one chip missing, no IRQ, and removal in both orders.
- Runtime tests should validate EDID reads over STDP2690, HPD IRQ clearing, link-state transitions from STDP4028, and connector creation vs no-connector attach.
