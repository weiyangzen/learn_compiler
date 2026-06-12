# Research: sources/linux/drivers/irqchip/irq-stm32-exti.c

## Purpose
This file implements early irqchip support for STM32 EXTI blocks on STM32F4 and STM32H7 families. It exposes external interrupt lines through generic IRQ chips and chained parent IRQ handlers.

## Important APIs/Data Structures
`struct stm32_exti_bank` describes per-bank register offsets. `struct stm32_exti_drv_data` selects bank arrays per SoC. `struct stm32_exti_chip_data` caches wake, mask, and trigger state for suspend/resume. Generic irqchips handle ack, mask, unmask, wake, and type setting.

## Control Flow
`stm32_exti_init()` allocates host/chip data, maps MMIO, creates a linear domain sized by bank count, allocates generic chips, initializes each bank, and chains all parent interrupts listed in the node. The chained handler scans each bank's pending register and calls `generic_handle_domain_irq()`. Type setting updates rising/falling trigger registers; suspend saves trigger registers and masks to wake-active lines; resume restores trigger and mask state.

## Dependencies
The driver depends on OF address/IRQ discovery, irqdomain generic chip helpers, chained IRQ handling, raw spinlocks via generic chips, and STM32 register layout data.

## Integration Points
Compatible strings are `st,stm32-exti` and `st,stm32h7-exti`. Child interrupts use two-cell specifiers. Parent IRQs listed on the EXTI node are all chained to the same domain handler.

## Risks
The IP has no reset, so hot reboot residue is explicitly cleared; missing that would cause spurious interrupts. Wake handling relies on generic chip caches. Parent IRQ ordering and the number of listed parent interrupts must match hardware expectations.

## Test/Build Signals
The file is built through `IRQCHIP_DECLARE` early init. Runtime validation includes bank init logs, pending-bit dispatch across all banks, trigger configuration, wake suspend/resume, and absence of stale pending interrupts after boot.
