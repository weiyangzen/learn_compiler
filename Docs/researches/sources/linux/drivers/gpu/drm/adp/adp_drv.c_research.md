# Research: sources/linux/drivers/gpu/drm/adp/adp_drv.c

## Purpose

`adp_drv.c` implements the core Apple Display Pipe DRM/KMS driver. It registers a platform driver for `apple,h7-display-pipe`, maps display frontend/backend MMIO, creates a DRM device with a single primary plane, CRTC, encoder, and bridge connector, handles atomic plane/CRTC updates, manages vblank interrupts, and binds to the downstream MIPI/bridge component.

## Important APIs/Data Structures

The private state is `struct adp_drv_private`, embedding `struct drm_device` and `struct drm_crtc`, plus encoder, connector, next bridge, frontend/backend MMIO bases, mask buffer DMA state, IRQ numbers, and a pending vblank event pointer.

Important DRM operations include `adp_open()`, `adp_drm_gem_dumb_create()`, `adp_plane_atomic_check()`, `adp_plane_atomic_update()`, `adp_plane_atomic_disable()`, `adp_crtc_atomic_enable()`, `adp_crtc_atomic_disable()`, `adp_crtc_atomic_flush()`, `adp_crtc_enable_vblank()`, and `adp_crtc_disable_vblank()`. Register definitions cover ADP frontend interrupt/control/screen-size registers and backend blend, layer, source/destination, stride, framebuffer, mask, FIFO, scale, and pixel-format registers.

## Control Flow

Probe allocates the DRM device, stores driver data, maps named `be` and `fe` resources, obtains named IRQs, finds the remote graph node, adds a component match, and registers as a component master. Master bind enables frontend FIFO control, gets the next bridge, initializes mode config, requests the frontend IRQ, and registers the DRM device.

Mode setup initializes DRM mode config bounds from the hardware screen-size register, allocates the primary XRGB8888 plane, initializes the CRTC, allocates a DSI encoder, attaches the bridge chain without an immediate connector, creates a bridge connector, initializes vblank, and resets mode config.

Atomic plane update writes source/destination position and size, stride, framebuffer DMA address, layer enables, scale bypass, layer control, and pixel format. Atomic CRTC enable configures blend registers and turns vblank on; disable turns planes/blend off. Atomic flush allocates or resizes a coherent mask buffer for the current mode, writes the mask IOVA, triggers FIFO sync, and queues page-flip events to be completed by vblank handling when needed.

The frontend IRQ handles vblank status, calls `drm_crtc_handle_vblank()`, sends deferred events once control bits indicate the expected state, and clears interrupt status. Unbind unregisters DRM, shuts down atomic state, and frees the IRQ.

## Dependencies

The file depends on Linux platform, OF graph, component framework, IO polling, DMA coherent allocation, IRQ APIs, and a broad set of DRM helpers: atomic, bridge, bridge connector, DMA GEM, GEM framebuffer, GEM atomic/shadow helpers, OF bridge helpers, probe helpers, vblank, and mode config.

## Integration Points

Device-tree compatible `apple,h7-display-pipe` starts the platform driver. The display pipe integrates with the MIPI companion or downstream bridge through OF graph/component matching and `drm_bridge_attach()`. Userspace integrates through DRM file operations, dumb-buffer creation, mmap, atomic KMS, vblank, and page-flip events. The driver deliberately refuses opens from processes whose command name begins with `X` to avoid Xorg modesetting interactions with a non-desktop touchbar device.

## Risks

The driver is tightly coupled to hardware register programming and device-tree endpoint/resource names. The X11 open workaround is process-name based and may be brittle. `adp_crtc_atomic_flush()` allocates coherent memory and immediately `memset()`s it without an explicit NULL check after allocation, so allocation failure would be risky. Page-flip event completion depends on vblank and specific frontend control bits; mistakes can leak or stall events. The mode bounds intentionally restrict framebuffer size for non-desktop behavior, which may surprise generic userspace.

## Test/Build Signals

Build signals include successful compilation of `adpdrm.o` under `CONFIG_DRM_ADP` with all selected DRM helpers. Runtime signals include successful mapping of `be`/`fe` resources, IRQ acquisition, component bind, bridge attach, DRM device registration, mode config reset, vblank interrupts, atomic commits, framebuffer scanout, and clean unbind/shutdown.
