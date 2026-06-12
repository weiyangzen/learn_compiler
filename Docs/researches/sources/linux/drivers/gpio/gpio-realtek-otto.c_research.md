# Research: sources/linux/drivers/gpio/gpio-realtek-otto.c

## Purpose
`gpio-realtek-otto.c` supports Realtek Otto-family GPIO banks and their edge-triggered interrupt hardware. It handles normal and reversed port layouts, optional interrupt disablement, and per-CPU interrupt masks on selected SoCs.

## Important APIs/data structures
`struct realtek_gpio_ctrl` embeds `gpio_generic_chip`, stores register bases, a CPU interrupt-mask base, a cpumask of maskable CPUs, raw spinlock, per-line interrupt mask/type arrays, and layout-specific callbacks for bank read/write and IMR bit position. Device flags select disabled interrupts, reversed port order, and per-CPU interrupt masks. The immutable `realtek_gpio_irq_chip` supplies ack, mask, unmask, set_type, and set_affinity.

## Control flow
Probe gets match flags, reads optional `ngpios`, maps the primary register range, selects byte order and IMR mapping functions, initializes a generic GPIO chip for DATA and DIR registers, and optionally installs a gpio IRQ chip if interrupts are enabled and a parent IRQ exists. For per-CPU interrupt masks it maps a second resource and derives the number of supported CPUs from resource size. IRQ init clears all IMR selections, clears pending ISR bits, and enables each line in CPU masks. The chained handler reads ISR status and dispatches set bits through the gpio IRQ domain.

## Dependencies
The driver depends on OF match data, platform MMIO resources, optional parent IRQs, generic GPIO helpers, cpumask APIs, raw spinlocks, and chained IRQ dispatch.

## Integration points
Supported compatibles include `realtek,otto-gpio`, `realtek,rtl8380-gpio`, `realtek,rtl8390-gpio`, `realtek,rtl9300-gpio`, `realtek,rtl9310-gpio`, and `realtek,rtl9607-gpio`. The gpiochip is dynamic-numbered. IRQ affinity hooks integrate with per-CPU hardware masks when available.

## Risks
Port order is a major correctness risk because ISR and IMR layout can differ by SoC. Interrupt masking and trigger type share the IMR field, so cached `intr_mask` and `intr_type` must stay synchronized with hardware. IRQ support is intentionally disabled for `realtek,otto-gpio` to avoid unsafe unknown port ordering. Per-CPU mask resources must match CPU count assumptions.

## Test/build signals
Build tests should cover generic GPIO and IRQ chip paths. Runtime signals include validating `ngpios <= 32`, GPIO direction/data behavior under both byte-order modes, interrupt delivery for rising/falling/both-edge only, no IRQ registration for disabled-interrupt compatibles, and IRQ affinity updates on per-CPU-mask variants.
