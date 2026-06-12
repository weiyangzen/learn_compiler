# Research: sources/linux/drivers/mfd/wm8994-irq.c

## Purpose
This file provides interrupt-controller support for WM8994-family MFD devices. It maps codec, GPIO, clock, microphone-detect, and thermal events into a regmap IRQ chip and includes a small edge-trigger workaround path for systems where the parent interrupt is delivered through a GPIO line.

## Important APIs/Data Structures
- `wm8994_irqs[]` maps logical `WM8994_IRQ_*` indices to status-register offsets and event masks.
- `wm8994_irq_chip` describes the two-register regmap IRQ controller with status, mask, and acknowledge bases.
- `wm8994_irq_init()` registers the regmap IRQ chip and enables the device top-level interrupt.
- `wm8994_irq_exit()` removes the registered IRQ chip.
- `wm8994_edge_irq_chip`, `wm8994_edge_irq_ops`, and `wm8994_edge_irq()` implement the nested edge-trigger shim.

## Control Flow
`wm8994_irq_init()` returns early when no parent IRQ is configured. Otherwise it chooses IRQ flags from platform data or defaults to high-level oneshot triggering. If edge-trigger flags are requested, it verifies or rewrites the IRQ from `pdata->irq_gpio`, requests that GPIO as input, creates a one-entry IRQ domain, registers the regmap IRQ chip against the synthetic nested IRQ, and requests the real threaded GPIO IRQ. For level-triggered configurations it registers the regmap IRQ chip directly on the parent IRQ. On success it writes `0` to `WM8994_INTERRUPT_CONTROL` to unmask the top-level interrupt.

## Dependencies
- Kernel regmap IRQ, IRQ domain, threaded IRQ, GPIO, MFD, and interrupt APIs.
- WM8994 core and platform-data headers provide `struct wm8994`, IRQ constants, register masks, `irq_base`, and `irq_gpio`.
- The parent core calls `wm8994_irq_init()` during device initialization and `wm8994_irq_exit()` during teardown.

## Integration Points
- The codec child receives thermal IRQ resources, while the GPIO child receives `WM8994_IRQ_GPIO(1)` through `WM8994_IRQ_GPIO(11)` resources from the MFD core.
- Board platform data can override trigger flags and specify the GPIO backing an edge-triggered IRQ line.
- `regmap_add_irq_chip()` exposes nested Linux IRQs to child drivers using the parent's regmap and optional `irq_base`.

## Risks
- The edge-trigger path spins in a `while (gpio_get_value_cansleep(...))` loop and repeatedly handles the nested IRQ until the line drops; a stuck-high GPIO can keep the threaded handler busy.
- GPIO 9 is mapped with `WM8994_GP8_EINT` in the IRQ table, which is a suspicious mask choice and should be treated carefully when debugging GPIO interrupt routing.
- `wm8994_irq_exit()` always passes `wm8994->irq` to `regmap_del_irq_chip()`, while the edge-trigger path registered the chip against a synthetic mapping; teardown behavior depends on the regmap IRQ core tolerating that pairing.
- `irq_domain_create_linear()` is not checked for failure before `irq_create_mapping()` is used.

## Test/Build Signals
- Build signals include successful resolution of regmap IRQ and IRQ-domain APIs.
- Runtime signals include successful `regmap_add_irq_chip()`, successful GPIO request on edge-triggered boards, and child-driver ability to request mapped codec/GPIO IRQs.
- Hardware validation should exercise both level-triggered and edge-triggered configurations, top-level unmasking, and interrupt clear/ack behavior through the status registers.
