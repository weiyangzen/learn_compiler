# Research: sources/linux/drivers/i2c/busses/i2c-gxp.c

## Purpose

`i2c-gxp.c` drives the HPE GXP I2C controller. It supports master transfers and, when `CONFIG_I2C_SLAVE` is enabled, target/slave operation through Linux I2C slave callbacks.

## Important APIs and Data Structures

- `struct gxp_i2c_drvdata` holds device registers, shared global interrupt regmap state, transfer progress, current message buffer state, adapter, completion, engine number, and optional slave client.
- The state enum covers address, read-data, write-data, NACK, error, and completion phases.
- `gxp_i2c_algo` exposes `.xfer`, `.functionality`, and conditional `.reg_slave`/`.unreg_slave`.
- Register constants describe per-engine I2C command/status registers plus global interrupt status/enable registers accessed through a syscon regmap.

## Control Flow

Probe obtains the `hpe,sysreg` regmap once, disables global I2C interrupts, maps the per-engine register resource, derives the engine index from the mapped address, requests a shared IRQ, parses firmware timing, initializes controller registers, enables the engine interrupt bit, and registers the adapter.

Master transfer sets the current message list, starts the address phase, and waits for completion. The IRQ handler first checks the global interrupt status bit for this engine, handles controller error bits, optionally dispatches slave command/data events, then advances the master state machine. Address ACK moves to read or write handling; read IRQs pull bytes from `GXP_I2CSNPDAT` and issue ACK/NACK commands; write IRQs check data ACK and push the next byte. Between messages it emits a restart rather than completing the whole transfer.

## Dependencies

Kconfig exposes `CONFIG_I2C_GXP`, dependent on `ARCH_HPE_GXP` or `COMPILE_TEST`. The file uses platform devices, MMIO accessors, completions, I2C timing parsing, regmap, and MFD syscon lookup.

## Integration Points

The OF compatible is `"hpe,gxp-i2c"`. A global syscon phandle named `hpe,sysreg` provides interrupt aggregation. The driver registers a standard adapter named `"HPE GXP I2C adapter"` and optional slave callbacks, so clients can use either master transactions or target mode depending on kernel configuration.

## Risks

Engine identification from the virtual address low bits is fragile if mapping assumptions change. The global `i2cg_map` is shared across all instances and initialized lazily, so probe ordering and removal must preserve consistent interrupt enable state. Master transfer timeout does not explicitly reset the controller. Slave and master handling share the same interrupt path, so ambiguous event bits can affect latency or dispatch.

## Test and Build Signals

Build with `CONFIG_I2C_GXP` and, for target mode, `CONFIG_I2C_SLAVE`. Runtime signals include syscon lookup success, one adapter per platform device, valid IRQ routing for each engine, successful multi-message repeated-start transfers, and correct NACK return values (`-ENXIO` for address NACK, `-EIO` for data NACK). Slave-mode testing should validate read-request, read-processed, write-requested, write-received, and stop events.
