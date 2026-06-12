# Research: sources/linux/drivers/i2c/busses/i2c-rcar.c

## Purpose
This file implements the Linux I2C adapter driver for Renesas R-Car I2C controller generations 1 through 4. It supports interrupt-driven master transfers, an atomic polling transfer path, slave mode, optional SMBus host-notify exposure, bus recovery, runtime power management, reset handling, and opportunistic DMA for longer messages.

## Important APIs/Data Structures
The central state object is `struct rcar_i2c_priv`, which embeds the `i2c_adapter` and tracks register base, clock, reset controller, IRQ, active message, transfer flags, DMA channels, slave client, and host-notify client. Hardware generation is captured by `enum rcar_i2c_type`. `rcar_i2c_algo` exposes `.xfer`, `.xfer_atomic`, `.functionality`, `.reg_slave`, and `.unreg_slave`. `rcar_i2c_bri` provides generic SCL recovery through register-level SCL/SDA overrides.

## Control Flow
Probe allocates state, maps registers, sets adapter fields, initializes DMA placeholders, enables runtime PM for clock calculation, initializes master/slave registers, selects the Gen2 or Gen3-style IRQ handler, registers the IRQ, and adds a numbered adapter. `rcar_i2c_master_xfer()` resumes the device, checks/recoveries bus state, resets Gen3+ hardware, initializes registers, requests DMA lazily, starts the first message, and waits for `ID_DONE`. The IRQ handlers clear bus phase early, process arbitration loss, NACK, STOP, send, receive, and slave events, then wake the wait queue. The atomic path polls `ICMSR` and invokes the same IRQ logic without enabling the interrupt wait flow.

## Dependencies
The driver depends on the Linux I2C core, platform-device infrastructure, OF match data, clock and runtime PM APIs, reset control, DMA engine APIs, wait queues, and generic I2C bus recovery. It uses MMIO accessors for controller registers and `i2c_parse_fw_timings()` for clock setup.

## Integration Points
Device tree compatible strings bind R-Car SoC variants to hardware generation data. The adapter is registered through `i2c_add_numbered_adapter()`. Slave clients integrate through `i2c_slave_event()` and host notify through `i2c_new_slave_host_notify_device()`. Runtime suspend/resume marks the adapter suspended/resumed but leaves low-level clock restore to transfer-time initialization.

## Risks
The IRQ path is intentionally lock-free because older hardware has timing-sensitive races around START/STOP phase changes. DMA is only valid for DMA-safe messages and has Gen3+ receive restrictions, so incorrect flag or position handling can corrupt transfers. Reset is refused while slave mode is active. Bus recovery depends on accurate SDA/SCL override semantics. Fast-mode-plus is only enabled for Gen4 when timing asks for it.

## Test/Build Signals
Build registration is via `module_platform_driver(rcar_i2c_driver)` and `MODULE_DEVICE_TABLE(of, rcar_i2c_dt_ids)`. Runtime signals include `"probed"` on successful probe and error logs for impossible SCL calculation, IRQ acquisition, and transfer failures. Functional coverage should exercise normal and atomic transfers, NACK, arbitration loss, SMBus block receive length validation, DMA fallback/cleanup, slave events, host notify, and suspend/resume marking.
