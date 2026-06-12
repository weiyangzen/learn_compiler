# Research: sources/linux/drivers/irqchip/irq-st.c

## Purpose
This file configures STiH407 system configuration bits that route selected devices to ARM A9 IRQ/FIQ channels. It is not a full irqdomain driver; it programs a syscon register according to device-tree properties.

## Important APIs/Data Structures
`struct st_irq_syscfg` stores the syscon regmap, syscfg register offset, accumulated config value, and external inversion state. `st_irq_xlate()` maps `dt-bindings/interrupt-controller/irq-st.h` device IDs to enable and channel-selection bits. `st_irq_syscfg_driver` is registered at `core_initcall()`.

## Control Flow
`st_irq_syscfg_probe()` gets match data for the syscfg register offset, obtains the `st,syscfg` regmap, stores driver data, then calls `st_irq_syscfg_enable()`. That function validates the two-entry `st,irq-device` and `st,fiq-device` arrays, translates each selected device/channel pair, applies optional `st,invert-ext`, and writes the resulting bitfield with `regmap_update_bits()`. Resume reapplies the cached configuration.

## Dependencies
The driver depends on syscon/regmap, OF properties, ST IRQ binding constants, platform driver registration, and PM resume hooks.

## Integration Points
The OF compatible is `st,stih407-irq-syscfg`. The integration surface is the shared syscfg register at offset `STIH407_SYSCFG_5102`; other interrupt consumers depend on this routing being configured before use.

## Risks
Invalid or missing two-element properties fail probe. Device IDs outside the ST binding are rejected. Since the file only programs routing state, errors may appear later as missing PMU/CTI/L2/external interrupts rather than immediate IRQ-domain failures.

## Test/Build Signals
Build signal is the `core_initcall(st_irq_syscfg_init)` platform driver registration. Runtime validation is a successful syscon lookup, correct bitfield update, and resume preserving routing.
