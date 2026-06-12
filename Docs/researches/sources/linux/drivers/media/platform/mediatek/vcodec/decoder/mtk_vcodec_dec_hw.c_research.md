# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_hw.c

## Purpose
`mtk_vcodec_dec_hw.c` implements the child hardware platform driver for decoder LAT/core/subsystem components used by subdevice-supported architectures.

## Important APIs/Data Structures
- `mtk_vdec_hw_match` maps child compatibles to `MTK_VDEC_LAT0`, `MTK_VDEC_CORE`, or `MTK_VDEC_LAT_SOC`.
- `mtk_vdec_hw_prob_done()` verifies all present hardware child nodes have probed.
- `mtk_vdec_hw_irq_handler()` handles child hardware IRQs and wakes the current context for the hardware index.
- `mtk_vdec_hw_init_irq()` requests a no-auto-enable IRQ.
- `mtk_vdec_hw_probe()` allocates `mtk_vdec_hw_dev`, initializes clocks/runtime PM, links to the parent decoder, maps registers, and sets subdevice readiness bits.

## Control Flow
The parent decoder populates child platform devices. Each child probe fetches parent driver data, initializes PM/clock state, determines its hardware ID from OF match data, stores itself in `main_dev->subdev_dev`, marks `subdev_bitmap`, initializes IRQ when supported, maps its misc registers, and installs the parent's subdevice-readiness callback if needed.

## Dependencies
It depends on platform/OF, runtime PM, IRQ APIs, decoder device/header definitions, decoder PM helper, and common interrupt wake helpers.

## Integration Points
The parent driver waits for these child probes before opening contexts on subdevice architectures. PM and current-context helpers use `subdev_dev[hw_idx]` populated here.

## Risks
LAT_SOC intentionally has no IRQ through `IS_SUPPORT_VDEC_HW_IRQ`; enabling one incorrectly would change hardware assumptions. The child stores `VDEC_HW_SYS` from the parent register base, so parent register mapping must be ready first.

## Test/Build Signals
Runtime signals are successful child probes, set bits in `subdev_bitmap`, mapped misc registers, IRQ wakeups for core/LAT hardware, and `subdev_prob_done()` returning zero during decoder open.
