# Research: sources/linux/drivers/input/serio/xilinx_ps2.c

## Purpose
This file implements a platform driver for the Xilinx XPS PS/2 controller. It exposes a device-tree-described memory-mapped PS/2 controller as a serio 8042-compatible port.

## Important APIs/Data Structures
`struct xps2data` stores the IRQ, lock, mapped register base, accumulated serio flags, serio pointer, and device pointer. The hardware accessors are `xps2_recv`, `xps2_interrupt`, `sxps2_write`, `sxps2_open`, and `sxps2_close`. Platform callbacks are `xps2_of_probe` and `xps2_of_remove`.

## Control Flow
Probe obtains the device-tree memory resource and IRQ, reserves and maps the memory range, disables interrupts, resets the controller, fills a `struct serio`, and registers it. Opening the serio port requests the IRQ, enables global and receive interrupts, and drains one pending byte. Interrupts acknowledge the status register, translate RX/TX errors into `SERIO_PARITY` or `SERIO_TIMEOUT`, read one byte when RX full is set, and forward it to `serio_interrupt()`. Close disables interrupts and frees the IRQ.

## Dependencies
The driver depends on OF address/IRQ helpers, MMIO big-endian accessors, request/release memory regions, platform devices, IRQ APIs, and the serio core.

## Integration Points
The OF match string is `xlnx,xps-ps2-1.00.a`. The registered serio port is named from the physical address and can bind standard PS/2 keyboard or mouse protocol drivers.

## Risks
Only one receive byte is processed per RX interrupt, so hardware FIFO behavior matters. The write path returns `-EAGAIN` immediately when TX is full. Remove recomputes the OF resource to release the memory region, so malformed device-tree state can affect cleanup diagnostics.

## Test/Build Signals
Build is through `module_platform_driver(xps2_of_driver)`. Runtime signals include successful memory reservation, reset logging, serio device registration, IRQ allocation on open, and downstream PS/2 protocol binding.
