# Research: sources/linux/drivers/pinctrl/mediatek/mtk-eint.c

## Purpose
This file implements MediaTek external interrupt support used by several MediaTek pinctrl cores. It creates an IRQ domain for EINT lines, programs mask/polarity/sensitivity/debounce registers, translates EINT lines to GPIO pins through callbacks, and supplies suspend/resume wake-mask handling.

## Important APIs/Data Structures
- `mtk_eint_do_init()`: initializes EINT register layout, pin mappings, IRQ domain, chip handlers, masks, and chained parent IRQ handling.
- `mtk_eint_do_suspend()` / `mtk_eint_do_resume()`: switch hardware masks between wake-enabled lines and normal current masks.
- `mtk_eint_set_debounce()`: programs hardware debounce for eligible level-sensitive debounce-capable pins.
- `mtk_eint_find_irq()`: maps an EINT hardware number to a Linux IRQ.
- `mtk_eint_irq_chip`: IRQ chip implementing mask, unmask, ack, type, wake, and resource callbacks.
- Exported debounce tables such as `debounce_time_mt2701`, `debounce_time_mt6765`, `debounce_time_mt6795`, and `debounce_time_mt6878`.

## Control Flow
Initialization chooses generic register offsets unless a controller supplies custom offsets, builds per-base pin counts and pin lists, allocates wake/current masks, creates a linear IRQ domain, initializes hardware domain/mask registers, maps each EINT line to a Linux IRQ, and installs a chained parent IRQ handler. Runtime IRQ handling scans each base and port status register, maps set bits back to EINT numbers, handles wake-only masking, dispatches child IRQs, handles dual-edge emulation by flipping polarity and raising soft IRQs for missed edges, and resets debounce counters when needed.

## Dependencies
The implementation depends on IRQ domains, chained IRQ handling, GPIO chip IRQ resource locking, MMIO accessors, platform/device allocation helpers, and the callback contract in `struct mtk_eint_xt` for GPIO number lookup, GPIO state reads, and switching a pin into EINT mode.

## Integration Points
MediaTek pinctrl drivers allocate and populate `struct mtk_eint`, then call `mtk_eint_do_init()` through their common core. GPIO `to_irq` and debounce callbacks call `mtk_eint_find_irq()` and `mtk_eint_set_debounce()`. PM hooks use `mtk_eint_do_suspend()` and `mtk_eint_do_resume()` to preserve wake behavior.

## Risks
The file performs indexed MMIO based on `instance`, `index`, `base_pin_num`, and `pin_list`; inconsistent pin descriptors can misroute interrupts or overrun per-base arrays. Dual-edge support depends on stable GPIO state reads while polarity is flipped. Debounce is only valid for supported hardware and non-edge-sensitive lines. The visible source contains duplicated tokens around `if (on)` and `goto err_cur_mask`; if present in the compiled source, those are compile or review hazards that should be verified by building.

## Test/Build Signals
Build signals include compiling with `CONFIG_EINT_MTK=y/m` and drivers that call the exported symbols. Runtime validation should cover IRQ mapping, rising/falling/both-edge/level type programming, GPIO resource lock/unlock, debounce programming, wake-enable suspend/resume, multiple EINT bases, and error paths for invalid or unsupported EINT lines.
