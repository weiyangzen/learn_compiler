# Research: sources/linux/drivers/pinctrl/samsung/pinctrl-exynos.c

## Purpose

This file implements Exynos-family external interrupt support and pad-retention handling for the common Samsung pinctrl/gpiolib driver. It supplies IRQ chips, IRQ-domain mapping, chained interrupt demultiplexing, suspend/resume save-restore helpers, wakeup-mask programming, and PMU-backed retention control.

## Important APIs/Data Structures

- `struct exynos_irq_chip` wraps `struct irq_chip` with EINT control, mask, pending, wake-mask register offsets, wake register count, and a wake-mask programming callback.
- `eint_wake_mask_values` stores per-wakeup-register masks used by wakeup IRQ chips.
- `exynos_gpio_irq_chip`, `s5pv210_wkup_irq_chip`, `exynos4210_wkup_irq_chip`, `exynos7_wkup_irq_chip`, `exynosautov920_wkup_irq_chip`, and `gs101_wkup_irq_chip` describe the register layout and IRQ callbacks for different interrupt blocks.
- `struct exynos_eint_gpio_save` stores GPIO EINT control, filter, and mask registers across suspend.
- Exported entry points are `exynos_eint_gpio_init()`, `exynos_eint_wkup_init()`, `exynos_pinctrl_suspend()`, `exynos_pinctrl_resume()`, `gs101_pinctrl_suspend()`, `gs101_pinctrl_resume()`, `exynosautov920_pinctrl_suspend()`, `exynosautov920_pinctrl_resume()`, and `exynos_retention_init()`.

## Control Flow

- `exynos_eint_gpio_init()` requests the controller's shared GPIO EINT IRQ, creates a linear IRQ domain for every `EINT_TYPE_GPIO` bank, clones the GPIO IRQ chip per bank, and allocates per-bank save storage.
- `exynos_eint_gpio_irq()` reads the service register, derives group and pin, then dispatches to the matching bank's IRQ domain with `generic_handle_domain_irq()`.
- `exynos_eint_wkup_init()` locates the child wakeup-EINT node, clones the matching wakeup IRQ chip into each wakeup bank, creates per-bank IRQ domains, and either installs per-pin chained handlers or collects banks behind a muxed chained handler.
- `exynos_irq_mask()`, `exynos_irq_unmask()`, `exynos_irq_ack()`, and `exynos_irq_set_type()` operate on the EINT registers selected either from chip-wide offsets or bank-specific explicit offsets.
- Suspend callbacks save GPIO EINT state and program wake masks for wakeup banks; resume callbacks restore saved EINT registers or reconfigure GS101 filter selection.
- `exynos_retention_init()` obtains the Exynos PMU regmap, initializes a runtime retention control object, and writes the release value to each configured retention register.

## Dependencies

- Uses Linux IRQ core, IRQ domains, chained IRQ handlers, clocks, raw spinlocks, OF helpers, regmap, and Exynos PMU helper APIs.
- Consumes `struct samsung_pin_bank`, `struct samsung_pinctrl_drv_data`, and retention structures from `pinctrl-samsung.h`.
- Consumes EINT offsets, trigger encodings, filter bit definitions, and wakeup demux helper structures from `pinctrl-exynos.h`.
- Called through `struct samsung_pin_ctrl` hooks populated by the Exynos ARM and ARM64 data files.

## Integration Points

- The common Samsung probe calls `exynos_eint_gpio_init()` and `exynos_eint_wkup_init()` when the selected controller data provides those callbacks.
- `samsung_gpio_to_irq()` depends on the per-bank IRQ domains created here to translate GPIO offsets into Linux IRQs.
- Common PM code calls the exported suspend/resume helpers for each bank when the selected controller data wires them in.
- Retention data arrays in the SoC description files use `exynos_retention_init()` as their initializer.

## Risks

- IRQ register selection is conditional on bank-specific offsets; mixing legacy Exynos offsets with ExynosAuto/GS101 explicit offsets would mask, ack, or configure the wrong register.
- Clock enable failures inside IRQ paths are logged but often cannot be recovered by the interrupt core, so register access depends on reliable optional clock wiring.
- Wakeup EINT setup mutates banks without direct per-pin interrupts to `EINT_TYPE_WKUP_MUX`; later suspend/resume logic must tolerate that changed type.
- The static `eint_num` counter is global to initialization flow; incorrect assumptions about multiple independent probe sequences could assign unexpected wakeup numbering.
- Filter programming for GS101 uses alive-bank filter layout and pin counts; incorrect `eint_fltcon_offset` data would affect glitch filtering for unrelated pins.

## Test/Build Signals

- Build signal: enabled Exynos Samsung pinctrl configs must link these exported functions and the Exynos PMU/regmap symbols.
- Probe signal: GPIO EINT setup requires a valid platform IRQ; wakeup setup requires a child node matching one of the `*-wakeup-eint` compatibles.
- Runtime IRQ signal: `gpio_to_irq()` should return valid IRQs for EINT-capable banks, and trigger type changes should select edge or level handlers correctly.
- Suspend/resume signal: GPIO EINT mask/control/filter registers should be restored after resume, and configured wakeup GPIOs should wake the system.
