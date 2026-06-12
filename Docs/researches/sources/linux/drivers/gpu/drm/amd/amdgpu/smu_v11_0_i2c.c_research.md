# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/smu_v11_0_i2c.c

## Purpose
`smu_v11_0_i2c.c` implements a Linux I2C adapter over the SMUIO v11 DesignWare-style I2C controller. It is used for SMU-owned EEPROM-style devices such as RAS and FRU EEPROMs, with bus arbitration mediated through SMU/DPM messages.

## Important APIs/data structures
- Exports `smu_v11_0_i2c_control_init` and `smu_v11_0_i2c_control_fini`.
- Defines I2C status/error bits: `I2C_OK`, NACK variants, timeout, software timeout, abort, and private `I2C_X_RESTART`.
- Defines `smu_v11_0_i2c_algo` with `master_xfer` and `functionality`.
- Defines `smu_v11_0_i2c_i2c_lock_ops` to request/release SMU bus access under `smu_i2c->mutex`.
- Registers one adapter in `adev->pm.smu_i2c[0]` and assigns it to RAS/FRU EEPROM bus pointers.

## Control flow
Transfers initialize the controller, then process each `i2c_msg`, adding a restart when address or direction changes and STOP on the last message. Writes poll TX FIFO-not-full, write data commands, then poll TX completion and abort-source bits. Reads emit read commands, poll RX FIFO-not-empty or address NACK, and collect data. Init disables clock gating, aborts stale activity if needed, disables the engine, configures master fast-mode capability, and writes fixed timing values. Fini disables the controller and aborts if disable does not complete.

## Dependencies
The file depends on SMUIO v11 register offsets/masks, AMDGPU PM/DPM bus access, SOC15 register accessors, Linux I2C core, Linux PCI, DRM logging, and mutex locking.

## Integration points
The adapter is registered with `devm_i2c_add_adapter`, so Linux I2C clients can issue transactions through AMDGPU. Lock operations call `amdgpu_dpm_smu_i2c_bus_access` to coordinate with firmware. RAS and FRU code discover the bus through `adev->pm.ras_eeprom_i2c_bus` and `adev->pm.fru_eeprom_i2c_bus`.

## Risks
Timing constants assume a 100 MHz reference clock and standard-mode values despite fast-mode controller capability. Clock gating re-enable is intentionally disabled because it can break later SMU bus use. `trylock_bus` always warns and fails, so atomic-context I2C use is unsupported. Missing STOP conditions can leave the engine active and require abort recovery. Error handling returns `-EIO` for any transfer failure, with details only in logs.

## Test/build signals
Build requires Linux I2C and SMUIO v11 generated headers. Runtime signals include successful adapter registration, EEPROM reads/writes through the I2C core, no SMU bus lock failures, no repeated NACK/timeout logs, and clean controller disable/abort behavior during fini.
