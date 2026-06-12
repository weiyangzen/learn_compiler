# Research: sources/linux/drivers/gpu/drm/radeon/atombios_i2c.c

## Purpose

This file implements the hardware-assisted I2C transfer path using the AtomBIOS `ProcessI2cChannelTransaction` command table. It adapts Linux `i2c_adapter` transfers to Radeon AtomBIOS I2C channels, including bus probes, chunking around AtomBIOS transfer-size limits, scratch-buffer reads, and capability reporting.

## Important APIs/Data Structures

- `radeon_atom_hw_i2c_xfer()` is the exported transfer callback for AtomBIOS hardware I2C adapters.
- `radeon_atom_hw_i2c_func()` reports adapter capabilities as `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`.
- `radeon_process_i2c_ch()` is the core helper that fills `PROCESS_I2C_CHANNEL_TRANSACTION_PS_ALLOCATION`, executes the AtomBIOS table, and copies read data from AtomBIOS scratch memory.
- `struct radeon_i2c_chan` supplies the DRM device, channel mutex, and AtomBIOS line number through `chan->rec.i2c_id`.
- Transfer limits are local constants: `ATOM_MAX_HW_I2C_WRITE` is 3 bytes and `ATOM_MAX_HW_I2C_READ` is 255 bytes. The comments identify these as AtomBIOS command limitations rather than hardware limits.

## Control Flow

- `radeon_atom_hw_i2c_xfer()` first recognizes a one-message, zero-length transaction as a bus probe. It sends a zero-byte write through `radeon_process_i2c_ch()` and returns the message count on success.
- For ordinary transfers, it iterates each `struct i2c_msg`, classifies it as read or write, selects the matching AtomBIOS maximum chunk size, and loops until the full message buffer has been transferred.
- `radeon_process_i2c_ch()` locks the I2C channel mutex and AtomBIOS scratch mutex, builds command arguments, and executes `ProcessI2cChannelTransaction` with the scratch lock already held.
- Writes treat the first byte as `ucRegIndex`; remaining bytes, up to the small AtomBIOS write limit, are copied into the little-endian data-out field.
- Reads set the register index/data-out fields to zero, then on successful firmware status copy data from AtomBIOS scratch memory into the caller's buffer using `radeon_atom_copy_swap()`.
- Any non-success AtomBIOS status becomes `-EIO`; write chunks over the AtomBIOS limit return `-EINVAL`.

## Dependencies

- Linux I2C core types such as `struct i2c_adapter`, `struct i2c_msg`, `I2C_M_RD`, and adapter functionality flags.
- Radeon device and I2C channel definitions from `radeon.h`.
- AtomBIOS table execution from `atom.h`, especially `GetIndexIntoMasterTable(COMMAND, ProcessI2cChannelTransaction)` and `atom_execute_table_scratch_unlocked()`.
- Shared endian/scratch-copy helper `radeon_atom_copy_swap()` implemented in `atombios_dp.c`.
- AtomBIOS scratch memory and `scratch_mutex` from `rdev->mode_info.atom_context`.

## Integration Points

- This transfer function is intended to be installed on Radeon I2C adapters for DDC/EDID, monitor control, and other display-side I2C traffic when AtomBIOS hardware I2C is used.
- It shares the same AtomBIOS scratch area and mutex discipline as DP AUX transactions, so it must coordinate with other firmware-table users.
- Connector probing code can use the zero-length bus-probe path to test for device presence.
- Read data goes through the common AtomBIOS copy-swap helper so big-endian platforms share behavior with the DP AUX path.

## Risks

- The write limit is only three bytes, and writes consume one byte as the register index, leaving at most two data bytes per chunk. Callers expecting large raw I2C writes may see repeated transactions with changed semantics.
- Chunked writes can be problematic for devices that require a single contiguous I2C transaction beyond the AtomBIOS command limit.
- The function returns the number of messages on success, not bytes transferred, matching I2C adapter convention; internal helper `radeon_process_i2c_ch()` returns zero on success.
- Scratch memory access is protected by two locks. Any future caller that bypasses the helper or changes lock order risks races or deadlock with AUX/AtomBIOS users.
- Firmware status is collapsed to `-EIO`, so callers do not receive detailed distinction between NACK, timeout, or other AtomBIOS I2C failures.

## Test/Build Signals

- Build signal: successful compilation verifies that the I2C adapter signatures, AtomBIOS parameter struct, and shared `radeon_atom_copy_swap()` declaration remain compatible.
- Probe signal: a zero-length probe should return `num` on success and an errno on firmware failure.
- EDID/DDC signal: monitor EDID reads through this adapter should succeed across chunk boundaries up to the 255-byte read limit.
- Debug signal: `hw i2c: tried to write too many bytes` and `hw_i2c error` identify write-size violations and firmware transfer failures.
- Endian signal: big-endian systems rely on `radeon_atom_copy_swap()` for read payload ordering, so DDC data corruption there would point to scratch-copy handling.
