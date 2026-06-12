# Research: sources/linux/include/dt-bindings/interrupt-controller/irq-st.h

## Purpose
This header defines STMicroelectronics syscfg interrupt selector constants for ST interrupt-controller bindings.

## Important APIs/Data Structures
It exports `ST_IRQ_SYSCFG_EXT_0`, `ST_IRQ_SYSCFG_EXT_1`, `ST_IRQ_SYSCFG_EXT_2`, `ST_IRQ_SYSCFG_CTI_0`, `ST_IRQ_SYSCFG_CTI_1`, `ST_IRQ_SYSCFG_PMU_0`, `ST_IRQ_SYSCFG_PMU_1`, `ST_IRQ_SYSCFG_pl310_L2`, `ST_IRQ_SYSCFG_DISABLED`, `ST_IRQ_SYSCFG_EXT_1_INV`, `ST_IRQ_SYSCFG_EXT_2_INV`, `ST_IRQ_SYSCFG_EXT_3_INV` for external interrupt inputs, CTI, PMU, PL310 L2, disabled state, and inverted external input variants.

## Control Flow
There is no runtime code in this header. During device-tree preprocessing, symbolic interrupt specifier cells expand to the numeric constants in this file; at boot, the matching irqchip driver and generic IRQ domain parse those cells into Linux IRQ mappings and trigger configuration.

## Dependencies
It has no include dependencies and is used as selector data in ST-specific interrupt configuration cells.

## Integration Points
ST platform DTS files use these constants when configuring syscfg-routed interrupt lines and inversion behavior.

## Risks
Selector values are not generic IRQ trigger flags. Mixing them with `IRQ_TYPE_*` values or choosing an inverted selector by mistake changes the physical signal interpretation.

## Test/Build Signals
Build signals are successful dtc preprocessing and `make dtbs_check` for DTS files that include this header. Runtime signals are irqchip probe success, expected `/proc/interrupts` entries, and device interrupts firing with the configured polarity or edge mode.
