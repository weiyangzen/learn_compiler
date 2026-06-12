# Research: sources/linux/drivers/gpu/drm/hisilicon/kirin/kirin_ade_reg.h

## Purpose
- Defines the HiSilicon Kirin ADE display-engine register map and enums for RDMA, clipping, compositor routing, LDI timing, interrupts, DSI pixel clock, and QoS.
- Provides the register-level vocabulary used by `kirin_drm_ade.c`.

## Important APIs/Data Structures
- Register macros cover ADE control/reload/reset, RDMA channels, overlay compositor, color transform bypass, clip units, LDI timing/control/interrupts, DSI clock gate, and QoS generator registers.
- Enums describe frame-end start behavior, framebuffer formats, ADE channels, scale/transform/overlay units, alpha modes, DSI pixel clock control, LDI formats/work modes/input sources, and QoS generator modes.
- `ade_update_bits()` performs masked field updates against MMIO registers.

## Control Flow
- This header has no independent control flow; runtime code uses it to program ADE initialization, CRTC mode setting, plane updates, vblank interrupts, and QoS setup.

## Dependencies
- Depends on bit macros and MMIO accessors available from including C files.
- Encodes Hi6220 ADE hardware layout and the channel/unit numbering expected by the ADE driver.

## Integration Points
- Included by `kirin_drm_ade.c` as the hardware register contract.
- Its format enums map from DRM fourcc formats through the ADE format translation table.

## Risks
- Field-offset mistakes directly corrupt display routing, alpha blending, or timing without necessarily causing compile failures.
- Many unit offsets are computed from channel indices; channel-count changes must stay within the documented register layout.
- The 64-bit `MASK()` macro is used for offsets above 32 bits, so callers must handle wide reload bit positions carefully.

## Test/Build Signals
- Build verifies macro and enum references from ADE code.
- Runtime validation includes primary/overlay plane updates, alpha formats, vblank interrupts, LDI timing, and scanout through the DSI path.
