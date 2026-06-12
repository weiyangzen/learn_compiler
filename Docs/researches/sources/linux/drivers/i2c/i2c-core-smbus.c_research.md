# Research: sources/linux/drivers/i2c/i2c-core-smbus.c

## Purpose

This file contains the always-available SMBus helper layer in the I2C core. It provides exported SMBus read/write APIs, Packet Error Checking helpers, SMBus-over-I2C emulation, transfer locking/retry logic, block-read fallback helpers, and SMBus alert-device creation hooks.

## Important APIs/Data Structures

- Exported protocol helpers include byte, byte-data, word-data, block-data, and I2C-block read/write functions.
- `i2c_smbus_xfer` is the locked public transfer entry point; `__i2c_smbus_xfer` is the unlocked lower-level entry used by mux and chip-control paths.
- `i2c_smbus_xfer_emulated` maps SMBus operations onto one or two `struct i2c_msg` transfers.
- PEC helpers include `i2c_smbus_pec`, `i2c_smbus_msg_pec`, `i2c_smbus_add_pec`, and `i2c_smbus_check_pec`.
- `i2c_new_smbus_alert_device` creates an Alert Response Address client at address `0x0c`.
- `i2c_setup_smbus_alert` detects firmware-described SMBALERT resources and instantiates the alert device when configured.

## Control Flow

- Simple exported helpers fill `union i2c_smbus_data`, call `i2c_smbus_xfer`, and translate the result into bytes, words, lengths, or errno.
- `i2c_smbus_xfer` locks the adapter segment with `__i2c_lock_bus_helper`, delegates to `__i2c_smbus_xfer`, and unlocks.
- `__i2c_smbus_xfer` checks suspended state and block lengths, emits tracepoints, masks supported flags, chooses native normal or atomic SMBus callbacks when available, retries `-EAGAIN`, and falls back to I2C emulation on `-EOPNOTSUPP`.
- Emulation builds `struct i2c_msg` arrays for each SMBus protocol, optionally allocates DMA-safe buffers for block operations, applies PEC, calls `__i2c_transfer`, copies read data back, and frees temporary DMA buffers.
- The block-data-or-emulated helper prefers native I2C block read, then falls back to word and byte reads when the device's register model allows it.

## Dependencies

- I2C adapter algorithms for native `smbus_xfer`, optional atomic variants, and fallback `master_xfer`.
- Core locking and suspend helpers from `i2c-core.h`.
- Tracepoints from `trace/events/smbus.h`.
- Firmware property APIs for SMBALERT resource discovery.
- Optional `CONFIG_I2C_SMBUS` extension module for actual SMBus alert handling.

## Integration Points

- Kernel I2C client drivers consume the exported SMBus helper functions.
- `i2c-dev.c` exposes `I2C_SMBUS` ioctls through these transfer paths.
- Mux and arbitration drivers call unlocked SMBus helpers while their caller already owns the bus lock.
- `i2c-smbus.c` binds the `smbus_alert` client created by `i2c_new_smbus_alert_device`.

## Risks

- SMBus emulation only works on adapters with compatible I2C transfer semantics; unsupported operations return `-EOPNOTSUPP`.
- Block lengths are bounded by `I2C_SMBUS_BLOCK_MAX`, and invalid caller data is rejected before hardware access.
- PEC handling mutates message lengths during checks, so callers must not reuse internal emulation messages afterward.
- Atomic transfer mode changes callback selection and can skip native SMBus support when only atomic I2C fallback exists.
- Some devices do not tolerate SMBus byte-style probing or emulated protocol variants.

## Test/Build Signals

- Build signal: tracepoints, SMBus helper exports, and optional `CONFIG_I2C_SMBUS` hooks compile.
- Runtime signal: adapters with native SMBus callbacks use them; adapters without native operation support fall back to I2C emulation where possible.
- Trace signal: `smbus_write`, `smbus_read`, `smbus_reply`, and `smbus_result` show protocol, command, data, and result.
- Negative signal: invalid block lengths return `-EINVAL`, unsupported controller features return `-EOPNOTSUPP`, and PEC mismatch returns `-EBADMSG`.
