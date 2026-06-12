# Research: sources/linux/drivers/i2c/busses/i2c-bcm-iproc.c

## Purpose
This driver supports Broadcom iProc I2C controllers in normal and NIC variants. It implements interrupt or polling master transfers, optional slave support for non-NIC controllers, FIFO management, speed selection, IDM indirect register access, and system sleep handling.

## Important APIs/Data Structures
- `struct bcm_iproc_i2c_dev` stores base/IDM mappings, type, adapter, completion, current message, FIFO counters, slave state, tasklet, and masks.
- `iproc_i2c_rd_reg()` / `iproc_i2c_wr_reg()` abstract direct versus IDM-mediated register access.
- `bcm_iproc_i2c_xfer_internal()` formats master commands and handles normal or process-call write/read transfers.
- `bcm_iproc_i2c_isr()` dispatches slave events before master events.
- `bcm_iproc_i2c_reg_slave()` and `bcm_iproc_i2c_unreg_slave()` manage slave address and tasklet setup.

## Control Flow
Probe maps registers, detects controller type from match data, maps IDM resources for NIC, disables slave support for NIC, initializes the controller, configures 100/400 kHz speed from `clock-frequency`, optionally requests IRQ, enables the block, and adds the adapter. Master transfer fills TX FIFO with address/data, sets RX threshold for reads, starts a command, then waits via IRQ completion or polling. ISR-driven processing drains RX FIFO, refills TX FIFO, and completes when start-busy clears. Slave RX events are deferred to a tasklet, while TX underrun events request bytes from the slave backend.

## Dependencies
Uses OF compatibles `brcm,iproc-i2c` and `brcm,iproc-nic-i2c`, platform MMIO resources, optional IRQ, I2C core, tasklets, spinlocks for IDM access, and sleep PM callbacks.

## Integration Points
Adapter quirks allow combined write-then-read, cap first combined writes to FIFO size, and cap reads at 255 bytes. Slave support integrates with `i2c_slave_event()` and is disabled by mutating algorithm callbacks for the NIC variant. PM suspend disables interrupts and controller; resume reinitializes and restores speed.

## Risks
The algorithm structure is global and the NIC probe clears slave callbacks, which can affect mixed-device scenarios if multiple variants coexist. Slave processing uses a tasklet and shared interrupt mask state, so disable/unregister ordering is important. Polling fallback must faithfully mimic ISR processing. Large writes depend on TX underrun interrupts for refill.

## Test/Build Signals
Validate both direct and NIC/IDM register access, IRQ and no-IRQ polling mode, 100/400 kHz DT settings, combined transfer quirks, NACK/lost-arbitration/status mapping, suspend/resume, and slave backend reads/writes for non-NIC controllers.
