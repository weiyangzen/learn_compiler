# Research: sources/linux/drivers/crypto/atmel-i2c.c

## Purpose
Provides the shared I2C transport and command-construction layer used by the Atmel secure-element drivers in this subset. It builds command packets with CRCs, manages wake/sleep sequencing, serializes access to the device, offers a workqueue for asynchronous requests, and validates that the secure element is locked and reachable.

## Important APIs/Data Structures
- `error_list[]`: translates 4-byte device status responses into loggable error text.
- `atmel_i2c_checksum()`: computes the little-endian CRC16 required by the protocol.
- Command builders: `atmel_i2c_init_read_config_cmd()`, `atmel_i2c_init_read_otp_cmd()`, `atmel_i2c_init_random_cmd()`, `atmel_i2c_init_genkey_cmd()`, `atmel_i2c_init_ecdh_cmd()`.
- Transport helpers: `atmel_i2c_wakeup()`, `atmel_i2c_sleep()`, `atmel_i2c_send_receive()`, and `atmel_i2c_status()`.
- Async helpers: `atmel_i2c_work_handler()`, `atmel_i2c_enqueue()`, `atmel_i2c_flush_queue()`, plus global workqueue `atmel_wq`.
- Probe validation: `device_sanity_check()` and `atmel_i2c_probe()`.

## Control Flow
Module init allocates a dedicated per-CPU workqueue. Consumers may either issue synchronous calls through `atmel_i2c_send_receive()` or queue asynchronous `atmel_i2c_work_data` objects via `atmel_i2c_enqueue()`. Each transaction grabs the per-client mutex, wakes the device by transmitting a zero-filled wake token, waits the required high period, reads and validates the wake status, transmits the command buffer, sleeps for the command-specific execution time, receives the response, and finally sends the sleep token. Command-building helpers fill the protocol header fields, response size, execution delay, and CRC before submission. Probe validates that the adapter supports full I2C transfers, reads the bus clock from ACPI or the `clock-frequency` property, rejects speeds above 1 MHz, allocates `struct atmel_i2c_client_priv`, precomputes the wake-token width, and performs a configuration-zone read to ensure the security zones are locked.

## Dependencies
- Shared protocol definitions from `atmel-i2c.h`.
- Kernel I2C, workqueue, CRC16, bit-reversal, delay, scatterlist, and device-property helpers.
- Consumers in this subset include `atmel-ecc.c` and `atmel-sha204a.c`.

## Integration Points
- Exports command builders and transport helpers as symbols for other crypto drivers.
- Serves as the common probe gatekeeper, so higher-level drivers reuse its validation instead of duplicating bus/sanity checks.
- The workqueue-based async model lets secure-element users present nonblocking crypto APIs while the underlying I2C flow remains serialized per client.

## Risks
- The transport logic assumes the secure element watchdog is managed solely by wake/sleep transitions; missed sleeps or retries could collide with watchdog expiry.
- `device_sanity_check()` rejects unlocked devices with `-ENOTSUPP`, which is correct for security but means development or factory states will not bind.
- All asynchronous work funnels through a single module-level workqueue; throughput and latency depend on that shared queue even when multiple clients exist.

## Test/Build Signals
- Build signals come from successful export of the helper symbols and compilation against I2C/workqueue APIs.
- Runtime signals include successful configuration-zone reads during probe, correct random/genkey/ecdh/read command execution, and workqueue-driven callbacks firing after `atmel_i2c_enqueue()`.
- Failure signals include protocol status logs from `error_list`, wake/read/write I2C errors, or probe rejection due to unsupported bus speed or unlocked zones.
