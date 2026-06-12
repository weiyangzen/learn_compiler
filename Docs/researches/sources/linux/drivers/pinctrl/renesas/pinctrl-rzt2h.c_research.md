# Research: sources/linux/drivers/pinctrl/renesas/pinctrl-rzt2h.c

## Purpose
This file implements the Renesas RZ/T2H and RZ/N2H pin controller and GPIO driver. It provides dynamic DT-driven mux groups, generic pin configuration, GPIO line control, optional hierarchical GPIO interrupt support, and basic noirq wakeup handling.

## Important APIs/data structures
`struct rzt2h_pinctrl` is the runtime state: pinctrl device/descriptor, generated pins, SoC pin data, non-safety and optional safety register bases, GPIO chip/range, IRQ bitmap, raw spinlock, group/function mutex, safety-region flag, and wakeup count. `struct rzt2h_pinctrl_data` holds the per-SoC port pin bitmap table and total port pin count.

Register macros describe per-port P/PM/PMC/PFC/PIN/DRCTL/RSELP offsets. `RZT2H_GET_BASE()` selects the safety or non-safety MMIO region by port number. `rzt2h_pinctrl_pctlops`, `rzt2h_pinctrl_pmxops`, and `rzt2h_pinctrl_confops` integrate with pinctrl. GPIO IRQ behavior is implemented by `rzt2h_gpio_irqchip`, `rzt2h_gpio_irq_map[]`, and the gpiochip hierarchical IRQ callbacks.

## Control flow
Probe allocates state, loads OF match data, maps the required `nsr` resource and optional `srs` resource, initializes locks, stores driver data, and calls pinctrl registration. If `srs` exists, safety ports are enabled and RSELP registers are initialized for ports 0 through 12.

Pinctrl registration builds one pin descriptor per possible port pin name, registers and enables pinctrl, then registers the GPIO chip. DT map parsing accepts either `pinmux` or `pins` properties. Mux nodes dynamically add one group and one function whose function data carries per-pin PFC values. `rzt2h_pinctrl_set_mux()` validates pins and writes each PFC field after temporarily moving the pin to GPIO/Hi-Z.

Pinconf get/set reads or modifies DRCTL bitfields for slew rate, pull disable/up/down, Schmitt input, and drive strength in microamps. GPIO request validates the pin and forces GPIO mode; direction and data callbacks use PM, P, and PIN registers. If the DT node is an interrupt controller, GPIO IRQ registration maps child GPIOs to parent IRQ numbers with `rzt2h_gpio_irq_map[]`, marks parent IRQs busy, programs PFC interrupt function 0, and releases mappings on IRQ-domain free.

## Dependencies
The driver depends on Linux pinctrl, GPIO, hierarchical IRQ, OF, platform-resource, PM sleep, spinlock, mutex, and MMIO APIs. It includes `dt-bindings/pinctrl/renesas,r9a09g077-pinctrl.h` for packed pinmux constants and local pinctrl headers. The hardware description must provide the `nsr` resource and may provide the optional `srs` resource.

## Integration points
The OF table supports `renesas,r9a09g077-pinctrl` and `renesas,r9a09g087-pinctrl`. Pinctrl consumers use DT `pinmux` and generic pinconf properties. GPIO consumers use the registered gpiochip and `gpio-ranges`; interrupt consumers require `interrupt-controller` on the pinctrl node and a valid parent IRQ domain. System sleep integration marks the device as a wakeup path when GPIO IRQ wake is active.

## Risks
Safety ports are invalid unless the optional safety register region is present, so board DT resource coverage directly affects valid pin ranges. The GPIO IRQ free path compares a GPIO hwirq-derived value against the parent IRQ bitmap index, which is subtle and worth testing for IRQ reuse. PFC interrupt mode takes pins out of GPIO mode, and direction reporting has special logic for that case. Pin config relies on correct port bitmaps; incorrect SoC tables can silently block valid pins or expose invalid ones.

## Test/build signals
Build signals are successful compilation with the RZ/T2H binding header and pinctrl/GPIO IRQ APIs. Runtime signals include successful `nsr` mapping, optional `srs` mapping for safety ports, valid `gpio-ranges`, pinctrl state application from DT, GPIO get/set/direction behavior, IRQ request/release and wake tests when `interrupt-controller` is present, and noirq suspend marking wakeup path when expected.
