# Research: sources/linux/drivers/i2c/busses/i2c-eg20t.c

## Purpose
This driver supports Intel EG20T PCH and LAPIS/ROHM ML7213/ML7223/ML7831 PCI I2C controllers. It exposes one or two normal-mode I2C channels through Linux adapters and performs interrupt-driven byte transfers.

## Important APIs/Data Structures
`struct adapter_info` owns up to `PCH_I2C_MAX_DEV` channel states and suspend state. `struct i2c_algo_pch_data` holds each adapter, parent info, MMIO channel base, buffer-mode flag, interrupt event flags, and transfer-in-progress marker. Register macros describe normal, buffer, and EEPROM reset modes, though normal mode is the supported transfer path. `pch_algorithm` exposes `.xfer = pch_i2c_xfer`.

## Control Flow
`pch_i2c_probe()` enables PCI, requests regions, maps BAR 1, initializes per-channel adapter metadata at 0x100-byte offsets, requests a shared IRQ, initializes each channel, and registers numbered adapters. `pch_i2c_xfer()` serializes all channels with a global mutex, rejects transfers while suspended, and calls read or write helpers for each message. Write and read helpers wait for bus idle on first message, emit 7-bit or 10-bit address phases, use wait queue events from the ISR, and issue STOP or repeated start between messages. `pch_i2c_handler()` scans channels, rejects unsupported modes, collects normal-mode interrupt bits, clears status, and wakes `pch_event`.

## Dependencies
The file depends on PCI APIs, shared IRQs, MMIO accessors, wait queues, mutexes, I2C core, and module parameters `pch_i2c_speed` and `pch_clk`.

## Integration Points
The PCI ID table maps device IDs to channel counts. Each channel is registered as a numbered adapter with parent PCI device. PM suspend marks the device suspended, waits for in-progress transfers, disables interrupts, and resume reinitializes channels.

## Risks
There is a global wait queue and mutex across channels, which simplifies serialization but limits concurrency. Error handling often reinitializes the whole channel and maps many hardware events to `-EAGAIN`. Buffer and EEPROM reset modes are detected but not supported by the ISR. Module clock/speed parameters are global and sanitized only during initialization.

## Test/Build Signals
Build requires PCI and I2C. Runtime signals include PCI resource mapping, shared IRQ handling, channel count matching device ID, 7-bit and 10-bit read/write transfers, timeout recovery, suspend waiting for active transfers, and adapter removal for all registered channels.
