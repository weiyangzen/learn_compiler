# Research: sources/linux/include/dt-bindings/interrupt-controller/amlogic,meson-g12a-gpio-intc.h

## Purpose
This header maps Amlogic Meson G12A GPIO interrupt controller input lines to stable device-tree IDs.

## Important APIs/Data Structures
It exports 100 `IRQID_*` constants for GPIOAO, GPIOZ, GPIOH, BOOT, GPIOC, GPIOA, GPIOX, and GPIOE pins. Representative IDs are `IRQID_GPIOAO_0`, `IRQID_GPIOAO_1`, `IRQID_GPIOAO_2`, `IRQID_GPIOAO_3`, `IRQID_GPIOAO_4`, `IRQID_GPIOAO_5`, `IRQID_GPIOAO_6`, `IRQID_GPIOAO_7`, `IRQID_GPIOX_19`, `IRQID_GPIOE_0`, `IRQID_GPIOE_1`, `IRQID_GPIOE_2`, among 100 exported constants/macros.

## Control Flow
There is no runtime code in this header. During device-tree preprocessing, symbolic interrupt specifier cells expand to the numeric constants in this file; at boot, the matching irqchip driver and generic IRQ domain parse those cells into Linux IRQ mappings and trigger configuration.

## Dependencies
It has no include dependencies; users combine these line IDs with trigger flags from the relevant interrupt binding where the interrupt specifier requires them.

## Integration Points
Meson G12A-family DTS files use these constants as GPIO interrupt-controller source cells for pin-backed interrupts.

## Risks
The IDs are tied to hardware pin-bank ordering. Confusing GPIO bank names or using a pinmux GPIO number instead of an `IRQID_*` value routes interrupts incorrectly.

## Test/Build Signals
Build signals are successful dtc preprocessing and `make dtbs_check` for DTS files that include this header. Runtime signals are irqchip probe success, expected `/proc/interrupts` entries, and device interrupts firing with the configured polarity or edge mode.
