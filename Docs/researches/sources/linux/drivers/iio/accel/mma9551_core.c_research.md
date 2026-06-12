# Research: sources/linux/drivers/iio/accel/mma9551_core.c

## Purpose
This file provides the shared MMA955xL mailbox transport and helper layer used by MMA9551 and MMA9553 platform drivers. It abstracts application-specific config/status reads and writes, GPIO event routing, version reads, power state control, acceleration access, scale reporting, sleep timing, and application reset.

## Important APIs/Data Structures
`struct mma9551_mbox_request` and `struct mma9551_mbox_response` model the 32-byte mailbox command protocol. `struct mma9551_version_info` captures firmware/device version data. The central internal API is `mma9551_transfer()`. Exported helpers include byte/word config/status reads and writes, multiword reads/writes, `mma9551_update_config_bits()`, `mma9551_gpio_config()`, `mma9551_read_version()`, `mma9551_set_device_state()`, `mma9551_set_power_state()`, `mma9551_sleep()`, `mma9551_read_accel_chan()`, `mma9551_read_accel_scale()`, and `mma9551_app_reset()`.

## Control Flow
`mma9551_transfer()` writes a request to mailbox zero, then polls via I2C reads until the response COCO bit is set or retries expire. It validates app ID, mailbox error code, and byte counts before copying response payload. Higher-level helpers choose command type, convert big-endian word payloads, and enforce maximum mailbox payload sizes. GPIO configuration writes app/bit routing registers and polarity. Power control updates the sleep/wake application config; runtime PM state changes wrap `pm_runtime_resume_and_get()` and `pm_runtime_put_autosuspend()`.

## Dependencies
The core depends on I2C transfers, delay helpers, IIO channel types, runtime PM, endian helpers, module exports, and `mma9551_core.h` constants.

## Integration Points
`mma9551.c` and `mma9553.c` import namespace `IIO_MMA9551` and rely on these helpers for all hardware mailbox access. The AFE acceleration helpers expose common X/Y/Z raw channels and a fixed scale to both platform drivers.

## Risks
The exported API explicitly requires callers to hold their own device lock; misuse can interleave mailbox commands. Mailbox responses collapse many device error codes into `-EINVAL`, so diagnostics depend on log text. Runtime PM helper behavior is conditional on `CONFIG_PM`, so call sites must still be correct when PM is compiled out.

## Test/Build Signals
The file exports all public helpers in namespace `IIO_MMA9551`. Validation should include mailbox timeout, app ID mismatch, error-code response, byte-count mismatch, endian conversion for words, GPIO polarity/routing, power-state bit updates, and shared acceleration read/scale behavior.
