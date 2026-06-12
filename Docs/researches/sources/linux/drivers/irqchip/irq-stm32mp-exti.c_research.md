# Research: sources/linux/drivers/irqchip/irq-stm32mp-exti.c

## Purpose
This file implements the STM32MP EXTI platform driver as a hierarchical interrupt controller over a parent GIC-like domain. It supports direct and event-routed EXTI lines, wake management, optional hardware spinlock coordination, secure/reserved event filtering, and suspend/resume.

## Important APIs/Data Structures
`struct stm32mp_exti_bank` describes register offsets, including trigger and security registers. `struct stm32mp_exti_drv_data` provides bank count and internal parent interrupt descriptors for STM32MP1/STM32MP13. `struct stm32mp_exti_chip_data` stores per-bank locks and caches. `stm32mp_exti_chip` handles event-routed lines, while `stm32mp_exti_chip_direct` delegates EOI/ack/type/retrigger mostly to the parent.

## Control Flow
`stm32mp_exti_probe()` allocates host data, optionally obtains a hardware spinlock, maps registers, initializes banks, checks RIF/CID ownership, finds the parent domain, and creates a hierarchical domain. Allocation validates the hwirq, rejects reserved secure events, selects the direct or EXTI chip based on the trigger register, then builds a parent fwspec either from `interrupts-extended` or from the SoC descriptor table. Mask/unmask update the EXTI IMR cache and optionally mask/unmask the parent. EOI clears rising and falling pending registers before parent EOI.

## Dependencies
The driver depends on platform devices, OF match data, MMIO, optional hwspinlock, parent irq domains, GIC binding constants, PM noirq hooks, and hierarchical irqdomain APIs.

## Integration Points
Compatible strings are `st,stm32mp1-exti` and `st,stm32mp13-exti`. The driver can use firmware `interrupts-extended` mappings or built-in descriptor arrays. Parent domains receive GIC-style fwspecs for mapped lines.

## Risks
Reserved secure/RIF events are rejected at allocation. Hardware spinlock acquisition can fail during type changes. Direct/event chip selection depends on a hardware trigger register. The file contains duplicated `return -EINVAL` and duplicated parent allocation return lines, which are local review/build signals.

## Test/Build Signals
This is a module platform driver with OF table and PM ops. Validation should cover descriptor-table and DT-described parent mappings, reserved event rejection, trigger configuration under hwspinlock, wake suspend/resume, and direct versus event-routed lines.
