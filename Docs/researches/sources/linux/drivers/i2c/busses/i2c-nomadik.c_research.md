# Research: sources/linux/drivers/i2c/busses/i2c-nomadik.c

## Purpose
`i2c-nomadik.c` implements the AMBA-based Nomadik/Ux500 I2C master controller driver, with newer Mobileye EyeQ compatibility handled inside the same AMBA driver. It exposes a Linux `i2c_adapter` for controller-mode transfers, programs controller timing from device-tree properties, and manages FIFO, interrupt, runtime PM, and error recovery for the hardware block.

## Important APIs/Data Structures
The main private state is `struct nmk_i2c_dev`, which stores AMBA device linkage, `struct i2c_adapter`, MMIO base, clock, IRQ, active client buffer state, FIFO thresholds, speed mode, timeout, stop/repeated-start state, and the `has_32b_bus` flag used by EyeQ variants. `struct i2c_nmk_client` tracks the current message address, buffer, remaining byte count, transferred byte count, and operation type. `struct i2c_vendor_data` records FIFO depth and whether the variant supports `MTDWS` for transaction-done-without-stop.

Important entry points are `nmk_i2c_probe()`, `nmk_i2c_remove()`, `nmk_i2c_xfer()`, `i2c_irq_handler()`, runtime PM callbacks, and the `nmk_i2c_algo` adapter algorithm. Hardware helpers include `setup_i2c_controller()`, `load_i2c_mcr_reg()`, `read_i2c()`, `write_i2c()`, `fill_tx_fifo()`, `flush_i2c_fifo()`, and `init_hw()`.

## Control Flow
Probe allocates `struct nmk_i2c_dev`, derives standard/fast/fast-plus/high-speed mode from `clock-frequency`, applies EyeQ-specific syscon speed mode when needed, maps AMBA resources, requests the IRQ, enables the clock, initializes hardware, and registers the adapter with `i2c_add_adapter()`. The driver is registered with `subsys_initcall()` because the bus can be needed early.

Transfers enter `nmk_i2c_xfer()`, which resumes runtime PM, retries the message list up to three times, programs clock/FIFO registers for each attempt, and sends each message through `nmk_i2c_xfer_one()`. Read and write setup load `I2C_MCR`, enable the controller, unmask FIFO and completion/error interrupts, then wait on `xfer_wq` until the IRQ handler marks completion. The IRQ handler drains RX FIFO, fills TX FIFO, handles transaction done with or without stop, and reports arbitration, bus, and FIFO-overrun errors by setting `priv->result` and waking the waiter.

## Dependencies
This file depends on AMBA bus registration, clock framework, runtime PM, OF properties, pinctrl PM state selection, regmap/syscon for Mobileye EyeQ5 OLB setup, and the I2C core. It uses MMIO accessors directly and switches between byte and 32-bit reads/writes for the EyeQ integration.

## Integration Points
The exposed integration point is the `i2c_adapter` with `master_xfer` and SMBus-emulated functionality including 10-bit addressing. Device-tree properties include `clock-frequency`, `i2c-transfer-timeout-us`, and Mobileye-specific `mobileye,olb` phandle data. AMBA IDs select STN8815 and DB8500 variant data, while OF matching inside probe recognizes EyeQ5/EyeQ6H for bus width and speed-mode side effects.

## Risks
The transfer path relies on interrupts and wait queues; missed interrupts or incorrect timeout scaling leave transfers to fail with `-ETIMEDOUT`. Repeated-start behavior depends on `has_mtdws`; variants without it cannot use the same completion interrupt. FIFO threshold clamping is essential because vendor FIFO depth differs. Error handling reinitializes hardware on aborts, but transient arbitration loss, bus errors, and FIFO overruns all collapse mostly to `-EIO`, which can obscure root cause. EyeQ 32-bit bus access and OLB programming are platform-specific and easy to regress with generic MMIO changes.

## Test/Build Signals
Build coverage comes from compiling the Nomadik I2C driver with AMBA, OF, PM, and regmap/syscon support enabled. Runtime signals include successful adapter registration, `dev_info()` initialization logs, timeout or abort-cause `dev_err()` output, and I2C client transfers that exercise reads, writes, repeated-start sequences, 10-bit addresses, runtime suspend/resume, and EyeQ 32-bit access paths.
