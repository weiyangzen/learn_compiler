# Research: sources/linux/drivers/i2c/busses/i2c-imx-lpi2c.c

## Purpose

`i2c-imx-lpi2c.c` implements the NXP/Freescale i.MX Low Power I2C controller. It supports master transfers through PIO, atomic PIO, and optional DMA; SMBus block reads; I2C target mode; bus recovery setup; runtime PM; and SoC-specific clock/IRQ handling.

## Important APIs and Data Structures

- `struct lpi2c_imx_struct` stores the adapter, clocks, MMIO base, current RX/TX buffers, completion, peripheral clock rate, message progress, FIFO sizes, bitrate/mode, recovery info, DMA state, optional target client, IRQ, and hardware data flags.
- `struct lpi2c_imx_dma` stores DMA channel, buffer, mapping, RX command buffer, burst, and direction state.
- `struct imx_lpi2c_hwdata` captures SoC quirks for irqsteer and LPCG clock prepare/unprepare requirements.
- `lpi2c_imx_algo` exposes master `.xfer`, `.xfer_atomic`, functionality, and target `.reg_target`/`.unreg_target`.
- Register command values encode start, stop, transmit, and receive commands in the MTDR command FIFO.

## Control Flow

Probe matches SoC data, maps the register resource, gets IRQ, fills adapter fields, obtains all clocks, reads `clock-frequency`, requests the IRQ, enables clocks and runtime PM, reads FIFO sizes from `LPI2C_PARAM`, initializes optional pinctrl-based recovery info, attempts DMA channel setup, registers the adapter, and autosuspends.

Each transfer enables the master with runtime PM, resets and configures timing, emits a START command, then handles zero-length quick transfers, PIO, DMA, or atomic PIO. PIO read initializes receive commands, handles SMBus block-read length specially, and waits for IRQ completion. PIO write fills the TX FIFO and waits for completion. DMA write maps the message buffer to the TX FIFO; DMA read uses RX DMA plus TX DMA command words that request receive chunks. After each message the driver verifies TX FIFO empty for writes, emits STOP, checks NACK, and disables the master.

The IRQ path dispatches to target mode when a target is registered and target status bits are enabled; otherwise it handles master TX/RX/NACK completions. Target mode reports Linux I2C slave events and manages target address, filters, clock hold, and stop/write/read events.

## Dependencies

Kconfig exposes `CONFIG_I2C_IMX_LPI2C`, dependent on `ARCH_MXC` or `COMPILE_TEST`, and selects `I2C_SLAVE`. The source uses OF compatibles for `fsl,imx7ulp-lpi2c`, `fsl,imx8qxp-lpi2c`, and `fsl,imx8qm-lpi2c`, clock bulk APIs, DMAengine, pinctrl, runtime PM, completions, IRQs, and I2C DMA-safe buffer helpers.

## Integration Points

It registers a normal OF-backed adapter named from the platform device, supports target mode through I2C core callbacks, uses pinctrl states for bus recovery and sleep/default PM states, and integrates DMA through `"tx"` and `"rx"` channels when available. Runtime suspend may free IRQs and unprepare clocks on SoCs that require it.

## Risks

The driver has many transfer paths; DMA failures before transfer can fall back to PIO, but once DMA starts it must clean up carefully. SMBus block-read handling mutates message length after reading the count byte and must keep MTDR non-empty to avoid premature NACK. Runtime PM and system suspend interactions are complex because some clients need the controller available in noirq phases. Target mode keeps the controller runtime-active while a target is registered. Timing setup can fail if requested bitrate cannot be represented.

## Test and Build Signals

Build with `CONFIG_I2C_IMX_LPI2C` and DMAengine options as applicable. Runtime tests should cover PIO read/write, atomic transfers, quick SMBus zero-length transfer, SMBus block read, DMA TX and RX including long reads over 256 bytes, DMA fallback to PIO, NACK and arbitration handling, bus recovery on stuck bus, target read/write/stop events, runtime autosuspend/resume, and system suspend/resume with target reinitialization.
