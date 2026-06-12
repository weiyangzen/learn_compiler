# Research: sources/linux/drivers/irqchip/irq-atmel-aic-common.c

## Purpose
`irq-atmel-aic-common.c` contains shared setup and helper code for AT91 AIC and AIC5 interrupt controllers. It centralizes trigger validation, priority field updates, generic-chip domain allocation, external IRQ metadata, and RTC/RTT boot-time interrupt fixups.

## Important APIs/Data Structures
- `struct aic_chip_data` stores the per-generic-chip external IRQ bitmask.
- `aic_common_set_type()` validates and encodes AIC trigger modes.
- `aic_common_set_priority()` edits the priority field in SMR values.
- `aic_common_irq_domain_xlate()` parses three-cell DT specifiers.
- `aic_common_of_init()` creates the linear domain and generic chips.

## Control Flow
The front-end driver calls `aic_common_of_init()` with its domain operations, name, IRQ count, and fixup table. The helper maps registers, allocates private per-chip data, creates a domain sized to whole 32-line chips, allocates generic chips, wires common EOI/wake/shutdown callbacks, marks external IRQs from `atmel,external-irqs`, and invokes SoC fixups. Trigger setup later flows through `aic_common_set_type()`.

## Dependencies
The file depends on OF properties, irqdomain generic chips, MMIO helpers, and Atmel RTC/RTT compatible nodes for erratum-style cleanup.

## Integration Points
It is directly included by `irq-atmel-aic.c` and `irq-atmel-aic5.c` through `irq-atmel-aic-common.h`.

## Risks
Only external IRQ lines may use low or falling modes; incorrect DT external IRQ lists cause `-EINVAL`. Fixups silently return if nodes or mappings are missing, so stale device interrupts can be hard to attribute.

## Test/Build Signals
Build signal is successful compilation of both AIC front ends. Runtime signals include domain creation, correct priority/type programming from three-cell interrupt specifiers, and absence of stuck RTC/RTT interrupts after boot.
