# Research: sources/linux/drivers/gpio/gpio-xilinx.c

## Purpose

This file implements the Xilinx AXI GPIO driver. It supports one or two GPIO channels, optional interrupts, runtime and system power management, and register saving/restoring for suspend. The driver exposes the controller through gpiolib and maps channel registers into a flat GPIO namespace.

## Important APIs/Data Structures

`struct xgpio_instance` stores the gpio chip, MMIO base, channel width and offset information, software state for data and tristate registers, IRQ enable/type state, locks, and clock/power state. Important helpers include `xgpio_regoffset`, `xgpio_read_ch`, `xgpio_write_ch`, `xgpio_read_ch_all`, and `xgpio_write_ch_all`. GPIO callbacks include get, set, set_multiple, direction input/output, request, and free. IRQ callbacks include ack, mask, unmask, set_type, and `xgpio_irqhandler`.

## Control Flow

Probe maps resources, reads device-tree properties describing channel widths, two-channel mode, default output values, and interrupt support, initializes saved register state, sets up the gpio chip, optionally configures the gpio irq chip, and registers the chip. GPIO operations calculate the channel and bit from the flat line number, update software bitmaps, and write the correct channel register. IRQ handling reads IP interrupt status, masks enabled pending lines, and dispatches child interrupts. Suspend/runtime suspend disables or saves state; resume restores registers and interrupt enable state.

## Dependencies

The driver depends on platform devices, OF matching, MMIO accessors, gpiolib, interrupt handling, spinlocks, clocks or runtime PM support, bitmap operations, and device PM operations. It also uses Xilinx-specific device-tree properties to describe channel layout and defaults.

## Integration Points

It matches `"xlnx,xps-gpio-1.00.a"` compatible devices and registers through `subsys_initcall`. GPIO consumers use the gpio chip, and interrupt consumers use gpiolib's irq domain when the platform supplies an IRQ. Runtime PM request/free hooks keep the device active while lines are in use.

## Risks

Two-channel offset math and channel widths must match firmware properties or flat GPIO offsets will hit the wrong register. Set_multiple spans channels and must keep masks aligned. Interrupt support depends on correct synchronization of global enable, IP interrupt enable, and pending status. PM paths must restore direction, data, and IRQ registers consistently.

## Test/Build Signals

Build signals are `MODULE_DEVICE_TABLE(of, xgpio_of_match)`, `subsys_initcall(xgpio_init)`, `module_exit(xgpio_exit)`, and `MODULE_DESCRIPTION("Xilinx GPIO driver")`. Runtime checks should cover single and dual channel layouts, get/set/set_multiple, direction changes, request/free PM behavior, interrupt ack/mask/unmask/type handling, and suspend/resume restore.
