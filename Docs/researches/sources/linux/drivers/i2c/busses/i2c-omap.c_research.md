# Research: sources/linux/drivers/i2c/busses/i2c-omap.c

## Purpose
`i2c-omap.c` implements the TI OMAP I2C bus adapter for multiple OMAP IP revisions. It supports IRQ and atomic polling transfers, FIFO and non-FIFO hardware, runtime/system PM, bus recovery through SYSTEST mode, errata workarounds, and OF/platform-data variant configuration.

## Important APIs/Data Structures
`struct omap_i2c_dev` stores MMIO base, IRQ, register map, completion, speed, flags, revision, FIFO state, active buffer, adapter, saved PM registers, errata flags, and optional mux state. Register maps `reg_map_ip_v1` and `reg_map_ip_v2` abstract different IP layouts.

Core APIs include `omap_i2c_probe()`, `omap_i2c_init()`, `omap_i2c_reset()`, `omap_i2c_xfer_common()`, `omap_i2c_xfer_msg()`, `omap_i2c_xfer_data()`, `omap_i2c_isr_thread()`, `omap_i2c_runtime_suspend()`, `omap_i2c_runtime_resume()`, and bus recovery callbacks. The adapter algorithm provides `.xfer`, `.xfer_atomic`, and functionality reporting.

## Control Flow
Probe maps MMIO, reads OF/platform data, enables runtime PM, reads revision scheme, selects the register map, sets errata flags, discovers FIFO size, selects optional mux state, initializes timing and hardware, requests either the OMAP1 ISR or a threaded IRQ, and registers a numbered adapter with recovery info.

Transfers resume the device, wait for the BB bit to become valid, wait for bus free or recover, optionally set wakeup latency constraints, then process each message. `omap_i2c_xfer_msg()` programs target address, count, FIFO thresholds, transfer direction, 10-bit mode, high-speed mode, START, and STOP. IRQ or polling mode calls `omap_i2c_xfer_data()`, which handles NACK, arbitration lost, ARDY, receive drain/ready, transmit drain/ready, overrun, and underflow events. Completion errors are translated to Linux errno values, with reset/reinit on serious FIFO errors or timeout.

## Dependencies
The driver depends on platform devices, OF match data, clocks, runtime PM, pinctrl, mux consumer APIs, threaded IRQs, completions, the I2C core, and generic SCL bus recovery. It uses OMAP-specific platform data and register definitions from included Linux headers.

## Integration Points
OF compatibles cover `ti,omap4-i2c`, `ti,omap3-i2c`, `ti,omap2430-i2c`, and `ti,omap2420-i2c`. `clock-frequency` selects bus speed. The adapter exposes I2C, SMBus emulation without SMBus quick, protocol mangling, atomic transfer support, and `I2C_AQ_NO_ZERO_LEN`. Runtime PM autosuspend is used, and `subsys_initcall()` registers the driver early.

## Risks
Several hardware errata shape the control flow: I207 around RDR while busy, I462 waiting for XUDF before writes, and older hardware needing delayed STOP. BB-bit validity after reset is subtle in multi-master environments; bypassing `omap_i2c_wait_for_bb_valid()` can corrupt another transfer. FIFO sizing and 16-bit data register handling vary by revision. The threaded IRQ depends on completion ordering and careful STAT acknowledgement. PM code saves interrupt state and must not leave the controller inaccessible for suspend_noirq users.

## Test/Build Signals
Build with OF and legacy platform data, OMAP1 conditional ISR when applicable, PM, pinctrl, and mux support. Runtime signals include probe revision logs, successful numbered adapter registration, standard/fast/high-speed transfers, atomic polling transfers, FIFO drain/ready paths, 10-bit addressing, NACK/arbitration/timeout handling, SYSTEST bus recovery, runtime suspend/resume, and system suspend/resume with active I2C clients.
