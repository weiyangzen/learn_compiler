# Research: sources/linux/drivers/media/rc/sunxi-cir.c

## Purpose
This platform driver supports Allwinner sunXi IR receiver controllers. It configures the IR clocking/FIFO/interrupt hardware and converts FIFO run-length samples into rc-core raw IR events.

## Important APIs/data structures
`struct sunxi_ir_quirks` captures SoC differences: reset requirement and FIFO size. `struct sunxi_ir` stores the rc device, MMIO base, IRQ, FIFO size, clocks, optional reset, and keymap name. Register macros describe control, RX config, FIFO, interrupt enable/status, and sample configuration registers.

Key functions include `sunxi_ir_irq`, `sunxi_ithr_to_usec`, `sunxi_usec_to_ithr`, `sunxi_ir_set_timeout`, `sunxi_ir_hw_init`, `sunxi_ir_hw_exit`, suspend/resume, probe/remove/shutdown, and OF quirk tables.

## Control flow
Probe reads OF match data for quirks, gets APB and IR clocks, optionally gets reset, sets the IR clock rate from `clock-frequency` or the default 8 MHz, maps registers, allocates and registers an `RC_DRIVER_IR_RAW` device, requests IRQ, and initializes hardware.

The IRQ handler clears pending status, reads the FIFO count, clamps it to FIFO size, converts each FIFO byte into pulse/space and duration using `rx_resolution`, stores events with filtering, handles overflow, and sets idle plus wakes decoding on packet end.

## Dependencies
The driver depends on OF platform probing, clocks, reset controls, MMIO, interrupts, PM ops, and rc-core raw event APIs.

## Integration points
It integrates with device tree compatibles `allwinner,sun4i-a10-ir`, `allwinner,sun5i-a13-ir`, and `allwinner,sun6i-a31-ir`. It also honors optional `linux,rc-map-name`. The rc-core timeout setter writes the hardware idle threshold and records the rounded effective timeout.

## Risks
Timeout conversion depends on clock rate and 8-bit idle threshold limits, so requested timeouts are quantized and bounded. Probe registers the rc device before requesting IRQ and initializing hardware; error paths must preserve rc-core lifetime correctly. The remove path unregisters/free rc before `sunxi_ir_hw_exit`, while shutdown only exits hardware.

## Test/build signals
The OF table and `module_platform_driver` are the main build/autoload signals. Tests should cover all quirk variants, clock-frequency overrides, timeout min/max calculations, FIFO overflow, packet-end idle handling, suspend/resume hardware reinitialization, and optional reset handling.
