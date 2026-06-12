# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/atombios_i2c.c

## Purpose
`atombios_i2c.c` implements an I2C adapter backend that performs transactions through the ATOM BIOS `ProcessI2cChannelTransaction` command table. It provides hardware-assisted I2C access for display-related buses where the BIOS table owns the transaction mechanics.

## Important APIs/data structures
The public functions are `amdgpu_atombios_i2c_xfer`, `amdgpu_atombios_i2c_func`, and `amdgpu_atombios_i2c_channel_trans`. The internal worker `amdgpu_atombios_i2c_process_i2c_ch` fills `PROCESS_I2C_CHANNEL_TRANSACTION_PS_ALLOCATION` and executes the ATOM command. Important constants are `TARGET_HW_I2C_CLOCK`, `ATOM_MAX_HW_I2C_WRITE`, and `ATOM_MAX_HW_I2C_READ`. Runtime state comes from `struct amdgpu_i2c_chan`, its mutex, `struct i2c_adapter`, `struct i2c_msg`, and the ATOM scratch buffer.

## Control flow
`amdgpu_atombios_i2c_xfer` handles a zero-length single-message bus probe as a write transaction with no buffer. For each normal I2C message it chooses read or write flags, chunks the message to ATOM table limits, and calls the internal processor until the message is consumed. The processor serializes access with `chan->mutex`, maps writes into `ucRegIndex` plus up to two data bytes, points output through `lpI2CDataOut`, sets speed, slave address, line number, and byte count, executes the BIOS table, checks `ucStatus`, and copies read data back from ATOM scratch using `amdgpu_atombios_copy_swap`. The single-byte channel helper builds one direct write transaction.

## Dependencies
The file depends on Linux I2C types, DRM-to-AMDGPU conversion, `amdgpu.h`, `atom.h`, `amdgpu_atombios.h`, and `atombios_i2c.h`. It relies on ATOM definitions for `HW_I2C_WRITE`, `HW_I2C_READ`, status codes, command-table indexes, and argument layout.

## Integration points
This code plugs into AMDGPU's I2C/DDC infrastructure as an adapter algorithm. Display connector probing and firmware-mediated display operations can route DDC or auxiliary sideband-style I2C work through these functions when an `amdgpu_i2c_chan` is backed by ATOM BIOS.

## Risks
The ATOM command limits writes to three bytes and reads to 255 bytes, so callers with longer transfers rely on chunking. Write packing treats the first byte as a register index and copies only the remaining payload into a 16-bit output field; unexpected SMBus patterns can be rejected or misrepresented. The helper uses `slave_addr << 1` in the normal path but the direct `amdgpu_atombios_i2c_channel_trans` helper takes `slave_addr` as already supplied, so address-format assumptions must match callers. BIOS scratch-buffer ownership makes mutex coverage important.

## Test/build signals
Build signals are successful compilation against ATOM I2C structures and I2C core prototypes. Runtime signals include `DRM_ERROR` for overlong writes or missing buffers, debug messages for hardware I2C errors, return values of `-EINVAL` and `-EIO`, and successful DDC/I2C reads through display connector probing.
