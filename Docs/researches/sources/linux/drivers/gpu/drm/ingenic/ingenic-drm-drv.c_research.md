# Research: sources/linux/drivers/gpu/drm/ingenic/ingenic-drm-drv.c

## Purpose
`ingenic-drm-drv.c` implements the Ingenic JZ47xx DRM/KMS LCD controller driver. It manages SoC-specific format/capability tables, DMA descriptor chains, primary/overlay planes, palette handling, bridge/encoder/connector setup, vblank/clock synchronization, optional IPU component binding, and platform-driver lifecycle.

## Important APIs/Data Structures
`struct jz_soc_info` describes per-SoC clocks, OSD/alpha support, noncoherent DMA mapping, extended descriptors, burst size, max dimensions, and format tables. `struct ingenic_drm` embeds the DRM device, planes, CRTC, regmap, clocks, DMA descriptors, clock notifier, and private atomic object. `struct ingenic_dma_hwdesc` and `struct ingenic_dma_hwdescs` model hardware DMA descriptors and the C8 palette. `struct ingenic_drm_private_state` carries `use_palette`. Key functions cover CRTC enable/disable/check/flush/timing, plane check/update/config/disable, bridge atomic check/enable/disable, IRQ/vblank, GEM object creation, private state ops, bind/unbind/probe/remove, and SoC match tables.

## Control Flow
Probe either binds directly or, when IPU support and graph endpoint exist, registers as a component master. Bind initializes reserved memory, DRM device, mode config, MMIO regmap, IRQ, clocks, coherent DMA descriptors, plane descriptors, primary and optional overlay planes, optional IPU component plane, bridges/connectors for each output, vblank, clocks, OSD bits, pixel-clock notifier, private atomic state, DRM registration, and client setup. Atomic plane check validates no scaling, OSD positioning constraints, disabled/broken F0 constraints, palette use, noncoherent damage tracking, and forces modesets on plane geometry/depth changes. Plane update syncs noncoherent damage, writes descriptor address/cmd/extended fields, configures plane format/position on modeset, and updates palette on color-management changes. CRTC flush writes timings on modeset, updates pixel clock under a mutex, and arms vblank events. Bridge atomic check stores bus config and adjusts 3x8 serial bus timings.

## Dependencies
The driver depends on DRM atomic/KMS/GEM DMA helpers, regmap MMIO, component framework, OF graph/panel/bridge helpers, common clock/notifier APIs, reserved memory, and optional Ingenic IPU support through `ingenic_ipu_driver_ptr`. Register definitions and exported helper prototypes come from `ingenic-drm.h`.

## Integration Points
The driver sits between DRM planes/CRTC and downstream panels/bridges discovered from OF port 0. It provides helpers used by optional IPU code: `ingenic_drm_plane_config()`, `ingenic_drm_plane_disable()`, and `ingenic_drm_map_noncoherent()`. The bridge stores bus configuration later consumed by encoder mode set to program LCD CFG/RGBC. The clock notifier coordinates parent pixel-clock changes with vblank to avoid mid-frame clock updates.

## Risks
The descriptor chain and palette state depend on private atomic state being present in transactions that enable the CRTC. `priv->no_vblank` can make vblank enable fail when all planes are disabled. JZ4780 marks F0 as not working, so attempts to use it fail. Noncoherent SoCs require damage syncing; missing dirty tracking can display stale data. The clock notifier locks a mutex and waits for vblank during `PRE_RATE_CHANGE`, so no-vblank states and suspend/remove ordering need care.

## Test/Build Signals
Build coverage should include all SoC match-table formats and optional `CONFIG_DRM_INGENIC_IPU`. Runtime tests should cover direct and component-master probe, C8 palette/gamma LUT size 256, RGB565/XRGB8888/RGB888/XRGB2101010 formats by SoC, noncoherent damage updates on JZ4770, 3x8 bus timing adjustment, TV connector modes, vblank IRQ handling, clock changes during active scanout, and clean removal/shutdown.
