# Research: sources/linux/drivers/i2c/busses/i2c-cadence.c

## Purpose
This file implements the Cadence/Xilinx I2C controller driver with master, atomic master, optional slave mode, runtime PM, reset control, clock-rate notifier support, bus recovery, configurable FIFO depth, and transfer-size detection.

## Important APIs/Data Structures
- `struct cdns_i2c` is the main state object for MMIO, adapter, transfer buffers/counts, clock/reset, quirks, recovery, optional slave state, FIFO depth, and atomic status.
- `cdns_i2c_init()`, `cdns_i2c_setclk()`, and `cdns_i2c_calc_divs()` initialize control and timing.
- `cdns_i2c_master_isr()` and `cdns_i2c_slave_isr()` service role-specific interrupts.
- `cdns_i2c_master_common_xfer()` validates bus idle, manages HOLD/repeated-start behavior, and processes messages.
- `cdns_reg_slave()` / `cdns_unreg_slave()` switch the controller into or out of slave mode when enabled.

## Control Flow
Probe allocates state, records compatible-specific quirks, sets optional pinctrl bus recovery, maps registers, gets IRQ/clock/reset, enables runtime PM, registers a clock notifier, reads `clock-frequency` and FIFO depth, detects supported transfer size, computes dividers, requests IRQ, initializes hardware, and adds the adapter. Master transfer resumes runtime PM, switches from slave to master if needed and idle, waits for bus-free, sets HOLD for multi-message sequences, processes each message via send/receive helpers, resets on errors, and autosuspends. Atomic transfer uses polling and refuses the broken-HOLD quirk variant. Slave ISR converts data/complete/error interrupts into `i2c_slave_event()` callbacks.

## Dependencies
Uses clocks and clock notifiers, reset controller, runtime PM, pinctrl recovery, IRQs, iopoll helpers, OF matching, and Linux I2C master/slave APIs.

## Integration Points
Compatible `cdns,i2c-r1p10` enables `CDNS_I2C_BROKEN_HOLD_BIT`; `cdns,i2c-r1p14` uses default behavior. Adapter exposes I2C, 10-bit addressing, SMBus emulation except quick, SMBus block data, optional slave, and atomic transfers. Clock-rate changes are accepted only when dividers can still generate the requested bus speed.

## Risks
Large reads require transfer-size workarounds to avoid controller NACK when the size register reaches zero. Repeated start after receive is rejected on the broken-HOLD variant. Atomic transfer has special runtime clock handling and returns 0 for unsupported r1p10 atomic usage. Slave/master role switching must not occur while slave state is active.

## Test/Build Signals
Build with and without `CONFIG_I2C_SLAVE`. Runtime tests should cover 7-bit/10-bit transfers, SMBus block reads, repeated starts, large reads over FIFO depth, timeout reset, arbitration loss retry, clock-rate notifier changes, runtime/system suspend, bus recovery, atomic transfers, and slave read/write/stop events.
