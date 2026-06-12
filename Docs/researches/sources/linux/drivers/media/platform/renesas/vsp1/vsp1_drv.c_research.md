# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_drv.c

## Purpose
This file is the main platform driver for Renesas VSP1/VSP2 hardware. It probes resources, identifies the IP variant, initializes runtime PM and resets, creates all feature-gated media entities, wires media links or DRM/VSPX pipelines, handles WPF interrupts, and registers the platform driver.

## Important APIs/data structures
- `vsp1_device_infos[]` and `rzg2l_vsp2_device_info` describe supported hardware versions, feature flags, entity counts, generation, and UAPI mode.
- `vsp1_irq_handler()` handles WPF frame-end, frame-error, and underrun interrupt status.
- `vsp1_create_entities()` constructs media devices, V4L2 device, feature-specific entities, video nodes, links, and DRM/VSPX state.
- `vsp1_device_init()`, `vsp1_reset_wpf()`, and `vsp1_mask_all_interrupts()` perform hardware reset and baseline route/display-list setup.
- `vsp1_probe()` and `vsp1_remove()` own platform resource acquisition and teardown.

## Control flow
Probe allocates `struct vsp1_device`, maps MMIO, gets IRQ/reset/FCP resources, enables runtime PM, powers the device to read or synthesize version information, masks interrupts, requests IRQ, and creates entities. Runtime resume deasserts reset, initializes hardware when `info` is known, and enables FCP; suspend disables FCP and asserts reset. IRQ handling acknowledges per-WPF status, tracks underruns, and dispatches frame-end processing.

## Dependencies
It depends on all VSP1 entity headers, display-list, pipeline, video, DRM, VSPX, FCP, reset, runtime PM, platform device, OF match data, and V4L2/media APIs.

## Integration points
This is the root that instantiates the objects implemented by the other VSP1 files. It chooses between userspace V4L2 media-controller mode and internal DRM/VSPX mode. It exports `vsp1_device_get()`, `vsp1_device_put()`, and `vsp1_reset_wpf()` for other VSP1 paths.

## Risks
Hardware version tables must match actual SoC capabilities. Entity cleanup must handle partially-created graphs on probe failure. Runtime resume calls hardware initialization only after `info` is set, so early probe version reads depend on `vsp1_device_get()` without full init. IRQ handling assumes `wpf->entity.pipe` is valid for frame-end status.

## Test/build signals
Build signals include the full VSP1 aggregate linking. Runtime signals include successful OF match/probe, recognized IP version logs, entity and video node registration, no unsupported-version errors, frame-end interrupts reaching pipelines, and clean remove/runtime PM teardown.
