# Research: sources/linux/drivers/pinctrl/renesas/pinctrl-rzg2l.c

## Purpose
This file implements the Renesas RZ/G2L-family pin controller and GPIO driver. It covers mux setup, pin configuration, GPIO direction/value handling, hierarchical GPIO interrupt mapping, and suspend/resume register save/restore for multiple related SoCs including RZ/G2L, RZ/G3S, RZ/G3E, and RZ/V2H variants.

## Important APIs/data structures
The driver exposes a `platform_driver` named `pinctrl-rzg2l` and registers through `core_initcall()`. `struct rzg2l_pinctrl` is the runtime state: it holds the pinctrl descriptor, GPIO chip, register base, clock, SoC data, locks, IRQ slot bookkeeping, wakeup count, and PM caches. `struct rzg2l_pinctrl_data` describes per-SoC pin names, port pin configs, dedicated pins, variable pin config tables, custom pinconf parameters, and hardware callback hooks. `struct rzg2l_hwcfg` captures register offsets, drive-strength tables, function base, TINT start index, and OEN behavior.

Pin capability bits such as `PIN_CFG_IOLH_A`, `PIN_CFG_PUPD`, `PIN_CFG_NF`, `PIN_CFG_OEN`, `PIN_CFG_NOD`, and `PIN_CFG_SMT` drive validation and pinconf support. Packing macros encode port and dedicated pin metadata into `u64` values. The pinctrl operation tables are `rzg2l_pinctrl_pctlops`, `rzg2l_pinctrl_pmxops`, and `rzg2l_pinctrl_confops`; GPIO and IRQ behavior is exposed through `gpio_chip` callbacks and `rzg2l_gpio_irqchip`.

## Control flow
Probe allocates `struct rzg2l_pinctrl`, selects `rzg2l_pinctrl_data` from the OF match table, maps the register resource, enables the clock, initializes locks and wakeup state, and calls `rzg2l_pinctrl_register()`. Registration builds `pinctrl_pin_desc` entries for port pins and dedicated pins, attaches each pin's packed config as `drv_data`, registers and enables pinctrl, allocates PM register caches, and registers the GPIO chip.

Devicetree mapping accepts either `pinmux` arrays or `pins` string lists per node, parses generic pinconf properties, dynamically adds one generic group and one function per mux node, and emits mux/config maps. `rzg2l_pinctrl_set_mux()` validates each pin and writes PFC/PMC registers through `rzg2l_pinctrl_set_pfc_mode()`, temporarily moving pins to GPIO/Hi-Z before enabling the peripheral function.

Pinconf get/set validates the pin's capability flags before touching IEN, OEN, power-source, slew-rate, pull, drive-strength, open-drain, Schmitt, and RZ/V2H output-impedance registers. GPIO request forces GPIO mode, direction updates PM fields, get/set use P/PIN registers, and free returns lines to input. IRQ allocation maps GPIO pins onto TINT slots, enables ISEL routing, forwards trigger/wake/type operations to the parent irqchip, and frees TINT bitmap slots on IRQ-domain cleanup. Suspend caches port, dedicated, PFC, OEN, SD, Ethernet, and QSPI registers; resume restores special registers, PFC sequencing, normal/dedicated register state, and IRQ routing.

## Dependencies
The driver depends on the Linux pinctrl, pinmux, pinconf, GPIO, IRQ-domain, OF, clk, io, mutex, spinlock, and platform-device APIs. It includes Renesas pinctrl devicetree binding headers for packed pinmux constants and local pinctrl core headers under `drivers/pinctrl`. Hardware access assumes the RZ/G2L-style register layout and the parent interrupt controller described by devicetree.

## Integration points
Devicetree integration is through compatible strings such as `renesas,r9a07g043-pinctrl`, `renesas,r9a07g044-pinctrl`, `renesas,r9a08g045-pinctrl`, `renesas,r9a09g047-pinctrl`, `renesas,r9a09g056-pinctrl`, and `renesas,r9a09g057-pinctrl`. Pinctrl consumers use generated groups/functions and generic pinconf properties. GPIO consumers use the registered gpiochip, while interrupt consumers depend on the gpiochip's hierarchical IRQ path and the parent IRQ domain. PM integration uses `NOIRQ_SYSTEM_SLEEP_PM_OPS`.

## Risks
The packed `u64` config format is dense and easy to corrupt when adding SoC tables; mismatched pin maps, register offsets, or variable config entries can make valid DT pins fail validation or write the wrong register. PFC/PMC/OEN writes require strict lock/unlock and sequencing; errors can leave pins driving unexpectedly or stuck in peripheral mode. IRQ routing depends on finite TINT slots, correct `hwirq` bookkeeping, and valid parent-domain data. Suspend/resume code has broad hardware state coverage, so omissions in new capabilities or dedicated pins can cause wakeup, mux, or electrical-state regressions.

## Test/build signals
Build signals are successful compilation of this driver with the Renesas RZ/G2L pinctrl Kconfig path and the referenced binding headers. Runtime signals include probe logging `pinctrl-rzg2l support registered`, successful `gpio-ranges` validation, pinctrl state application from DT, GPIO direction/value tests, IRQ allocation and wake behavior through the parent irqchip, and suspend/resume retaining mux, GPIO, and pinconf state.
