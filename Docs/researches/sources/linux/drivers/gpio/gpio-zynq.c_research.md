# Research: sources/linux/drivers/gpio/gpio-zynq.c

## Purpose

This file implements the GPIO driver for Xilinx Zynq, ZynqMP, Versal, and related PMC GPIO controllers. It handles banked MMIO GPIO data, direction, output enable, interrupts, wakeup, runtime PM, system suspend/resume, and variant-specific bank sizes and quirks.

## Important APIs/Data Structures

`struct zynq_gpio` stores the gpio chip, mapped base, irq, clock, spinlock, PM context arrays, platform data, and wake state. `struct zynq_platform_data` describes variant bank counts, gpio counts, bank min/max ranges, and quirks. Register helpers include `zynq_gpio_get_bank_pin`, `zynq_gpio_is_zynq`, and `gpio_data_ro_bug`. GPIO callbacks are get, set, direction input/output, get_direction, request, and free. IRQ callbacks include mask, unmask, ack, enable, set_type, set_wake, reqres, relres, and bank/parent handlers.

## Control Flow

Probe selects platform data from the OF match table, maps registers, gets the parent IRQ and optional clock, initializes runtime PM, fills the gpio chip, configures the gpio irq chip, disables all interrupts, and registers the chip. GPIO operations translate flat pins to bank/pin positions and update data, direction, and output-enable registers under the lock where needed. IRQ type programming updates type, polarity, and any-edge registers and selects level or edge irq chip behavior. The parent handler scans bank interrupt status and dispatches child IRQs. Suspend saves context and handles wake policy; resume restores registers.

## Dependencies

The driver depends on gpiolib, MMIO accessors, platform devices, OF matching, clocks, runtime PM, generic irq domains, chained interrupt handling, spinlocks, bit operations, and Xilinx/Zynq register layout definitions.

## Integration Points

The OF table matches Zynq, ZynqMP, Versal, and PMC variants with different `zynq_platform_data`. GPIO consumers use a dynamic gpio chip. IRQ consumers use the gpiolib irq domain under the platform interrupt. PM integration includes request/free runtime PM references and system sleep callbacks.

## Risks

Bank range translation is central and variant-specific; incorrect platform data would corrupt register selection. Some variants carry data-readback quirks that change whether the data or data_ro register is trusted. IRQ type changes must synchronize type, polarity, and any-edge bits, and switch between edge and level irq chips. PM context restore must account for disabled or unused banks.

## Test/Build Signals

Build signals include `MODULE_DEVICE_TABLE(of, zynq_gpio_of_match)`, `module_platform_driver(zynq_gpio_driver)`, and `MODULE_DESCRIPTION("Zynq GPIO driver")`. Runtime checks should cover each variant's gpio count and bank layout, get/set/direction paths, IRQ type and wake behavior, request/free PM references, suspend/resume context restore, and remove-time runtime PM cleanup.
