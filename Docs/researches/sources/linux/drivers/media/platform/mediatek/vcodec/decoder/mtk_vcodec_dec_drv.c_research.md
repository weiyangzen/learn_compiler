# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_drv.c

## Purpose
`mtk_vcodec_dec_drv.c` is the main MediaTek V4L2 decoder platform driver. It probes resources, selects firmware, registers the video/media devices, manages file open/release, handles the single-core IRQ path, and tears down the decoder.

## Important APIs/Data Structures
- `mtk_vcodec_get_hw_count()` maps platform architecture to required hardware units.
- `mtk_vcodec_dec_irq_handler()` handles non-subdevice decoder interrupts and wakes the current context.
- `mtk_vcodec_get_reg_bases()` maps old and new register layouts, including optional VDEC_SYS syscon/regmap.
- `fops_vcodec_open()` and `fops_vcodec_release()` manage decoder contexts.
- `mtk_vcodec_probe()` and `mtk_vcodec_dec_remove()` implement platform lifecycle.
- `mtk_vcodec_match` maps SoC compatibles to stateful/stateless platform data.

## Control Flow
Probe allocates device state, identifies chip, selects SCP or VPU firmware from device tree, maps resources, creates workqueues, initializes locks, registers V4L2 and video devices, creates the mem2mem device, populates subdevices when needed, registers the media controller for stateless API, and initializes debugfs. Open creates a context, initializes controls and queues, loads firmware on first open, reads capabilities, initializes API-specific params, adds the context to the list, and creates debugfs state. Release unwinds M2M, codec instance, controls, debugfs, list entry, and context memory.

## Dependencies
It depends on platform/OF, regmap/syscon, runtime PM, V4L2, media controller, vb2 DMA-contig, firmware abstraction, decoder PM/hardware helpers, and interrupt helpers.

## Integration Points
This file wires Kconfig-built decoder components into `/dev/video*`. It selects stateful MT8173 pdata or stateless pdata for newer SoCs, and coordinates parent/subdevice probing through `of_platform_populate()` and `subdev_bitmap`.

## Risks
Resource error paths must match probe progress, especially workqueues, M2M device, media device, runtime PM, and firmware references. Register layout detection by named `misc` resource controls whether VDEC_SYS is MMIO or regmap-backed.

## Test/Build Signals
Runtime success appears as decoder video-device registration, optional media-device registration for stateless API, firmware capability logs on first open, and IRQ wakeups during decode. Build/link signals include OF match entries and `module_platform_driver()`.
