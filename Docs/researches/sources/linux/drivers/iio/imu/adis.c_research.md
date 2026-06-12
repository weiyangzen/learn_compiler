# Research: sources/linux/drivers/iio/imu/adis.c

## Purpose
This file implements the shared SPI register, reset, IRQ, status, startup, debugfs, and single-conversion helper library for Analog Devices ADIS16xxx IIO devices.

## Important APIs/Data Structures
- Exported register helpers include `__adis_write_reg()`, `__adis_read_reg()`, and `__adis_update_bits_base()`.
- Lifecycle helpers include `__adis_enable_irq()`, `__adis_check_status()`, `__adis_reset()`, `__adis_initial_startup()`, `adis_single_conversion()`, and `adis_init()`.
- `adis_default_ops` supplies default read/write/reset operations when drivers do not override them.
- Debugfs support exposes generic register access through `adis_debugfs_reg_access()`.

## Control Flow
`adis_init()` validates chip data, initializes locking and SPI chip-select delays, stores pointers, and sets page state. Register helpers switch ADIS pages when needed, compose multi-transfer SPI messages with required delays, and update cached page state. Startup uses optional reset GPIO or software reset, runs self-test, disables DRDY if possible, and checks product ID. Single conversions read the channel register, optionally check error status, and sign-extend or mask the value.

## Dependencies
Uses SPI, GPIO descriptors, mutexes, delays, unaligned big-endian helpers, IIO core, debugfs, and public ADIS definitions from `<linux/iio/imu/adis.h>`.

## Integration Points
Imported by ADIS device drivers through namespace `IIO_ADISLIB`. Device-specific `struct adis_data` supplies registers, timeouts, product IDs, status masks, burst settings, and optional custom operations.

## Risks
These are unlocked low-level helpers in many paths; callers must hold the ADIS state lock where required. Page caching and SPI transfer construction are central correctness points. Startup warnings on product-ID mismatch do not always fail probe.

## Test/Build Signals
Build requires `CONFIG_IIO_ADIS_LIB`. Runtime signals include reset/self-test/status messages, SPI read/write failures, optional product-ID warning, and debugfs register access when enabled.
