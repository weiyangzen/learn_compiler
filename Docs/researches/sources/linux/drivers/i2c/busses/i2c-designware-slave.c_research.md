# Research: sources/linux/drivers/i2c/busses/i2c-designware-slave.c

## Purpose
This file implements slave-mode support for Synopsys DesignWare I2C controllers. It lets the shared adapter register a single I2C slave client and dispatch controller interrupts into Linux `i2c_slave_event()` callbacks.

## Important APIs/Data Structures
The key exported functions are `i2c_dw_reg_slave()`, `i2c_dw_unreg_slave()`, `i2c_dw_isr_slave()`, and `i2c_dw_configure_slave()`. The implementation uses `struct dw_i2c_dev` fields `slave`, `status`, `irq`, `map`, and `slave_cfg`. Slave configuration sets `DW_IC_CON_RX_FIFO_FULL_HLD_CTRL`, `DW_IC_CON_RESTART_EN`, and `DW_IC_CON_STOP_DET_IFADDRESSED`.

## Control Flow
`i2c_dw_reg_slave()` verifies slave functionality, rejects concurrent or ten-bit slave registration, acquires the DesignWare hardware lock, runtime-resumes the device, disables the controller, stores the slave client, switches to slave mode, and releases the lock. `i2c_dw_unreg_slave()` masks interrupts, disables hardware, synchronizes IRQ, clears the slave, switches back to master mode, and runtime-suspends. `i2c_dw_isr_slave()` checks enabled/raw interrupt/status state, clears interrupt bits through specific clear registers, handles RX_FULL write requests/data, handles RD_REQ by asking the slave backend for bytes, and emits STOP events.

## Dependencies
It depends on `CONFIG_I2C_SLAVE`, DesignWare common lock and mode helpers, runtime PM, regmap, and Linux I2C slave event semantics.

## Integration Points
`i2c-designware-common.c` exposes `.reg_slave` and `.unreg_slave` in `i2c_dw_algo` when slave support is enabled and dispatches IRQs to `i2c_dw_isr_slave()` when `dev->mode == DW_IC_SLAVE`. `i2c_dw_configure()` calls `i2c_dw_configure_slave()` before master configuration.

## Risks
Only one slave can be active, and ten-bit slave addresses are not supported. Interrupt state transitions share `dev->status` with master code, so mode switching must occur with the controller disabled. `i2c_dw_configure_slave()` returns early in polling mode, so slave support is effectively unavailable without IRQs.

## Test/Build Signals
Build signals require `CONFIG_I2C_SLAVE`. Runtime tests should register/unregister a slave, exercise write-request/write-received/read-request/read-processed/stop events, verify IRQ synchronization during unregister, and confirm master mode resumes after slave removal.
