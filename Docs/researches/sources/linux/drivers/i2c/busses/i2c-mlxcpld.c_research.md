# Research: sources/linux/drivers/i2c/busses/i2c-mlxcpld.c

## Purpose
This file implements the Mellanox LPC-to-I2C CPLD bridge adapter. It exposes a numbered Linux I2C adapter backed by LPC I/O port accesses to CPLD registers, including support for combined write-then-read transfers and optional SMBus block reads depending on the CPLD capability register.

## Important APIs/Data Structures
- `struct mlxcpld_i2c_priv` contains the adapter, base LPC I/O address, mutex, current transfer descriptor, device pointer, SMBus block capability flag, and polling interval.
- `struct mlxcpld_i2c_curr_xfer` records the command direction, address width, data length, message count, and current message pointer.
- Register macros cover capability, control, half-cycle timing, command, address/data count, status, and data registers under `MLXPLAT_CPLD_LPC_I2C_BASE_ADDR`.
- Adapter quirks (`mlxcpld_i2c_quirks`, `_ext`, `_ext2`) describe different bridge data-window sizes and the maximum write prefix length for combined transfers.
- `mlxcpld_i2c_algo` implements `.xfer` and `.functionality`.

## Control Flow
Probe allocates private data, initializes the mutex, sets the fixed LPC base address and default polling interval, optionally reads platform data to choose 400 kHz or 1 MHz timing, reads the CPLD capability register, selects the proper adapter quirks for standard or extended buffer sizes, enables SMBus block functionality if advertised, copies the static adapter template, and registers a numbered adapter.

Transfers first validate that at least one message exists, all buffers are non-null, all messages use the same 7-bit address, and the address is not above `0x7f`. The driver sums message lengths, waits for the bridge to be free, resets the CPLD if it remains busy, prepares the current transfer state, locks the mutex, writes count registers and outbound payload into the data window, writes the command/address register to start hardware, then polls status until completion, NACK, or timeout. Successful reads pull data back from the data register window.

SMBus block reads are encoded by setting `MLXCPLD_I2C_SMBUS_BLK_BIT` in the address-count register when the second message is a one-byte `I2C_M_RECV_LEN` read. Completion then reads the returned data count and rejects values above `I2C_SMBUS_BLOCK_MAX`.

## Dependencies
- Linux I2C, platform device, mutex, delay, LPC I/O port helpers (`inb/inw/inl/outb/outw/outl`), regmap, and Mellanox platform data types from `linux/platform_data/mlxreg.h`.
- Platform data may provide a regmap-backed frequency selector and completion callback.
- Fixed CPLD LPC I2C base address `0x2000`; this driver does not use a memory resource from firmware.

## Integration Points
- Registers with the I2C core through `i2c_add_numbered_adapter()` and defaults to bus number 1 unless `pdev->id` supplies another number.
- Uses `I2C_AQ_COMB_WRITE_THEN_READ` quirks so the I2C core limits callers to hardware-supported combined messages.
- Platform hotplug data can adjust bridge frequency and receive notification after adapter registration.
- Removal deletes the adapter and destroys the mutex.

## Risks
- LPC data helpers cast arbitrary byte pointers to `u16 *` and `u32 *`; unaligned buffers may be architecture-sensitive even though x86 LPC platforms usually tolerate this.
- Busy recovery resets the CPLD block but cannot force an unfinished external bus transaction to complete.
- Transfer length is accumulated into a `u8`, so adapter quirks must prevent oversize requests before wraparound is possible.
- Only same-address transfers are supported; multi-address I2C message arrays are rejected.
- Frequency selection depends on platform data shape and mutates `polling_time`, so mismatched platform data can make polling too aggressive or too slow.

## Test/Build Signals
- Builds as a dual BSD/GPL platform driver named `i2c_mlxcpld`.
- Probe signals include frequency-regmap read errors, adapter registration failure, and capability-driven quirk selection.
- Runtime diagnostics report invalid message count, invalid buffers, invalid address, busy bridge, busy-after-reset, invalid SMBus block lengths, NACK, and timeout.
- Test coverage should include standard and extended capability bits, write-only, read-only, combined write-read, SMBus block read, NACK, and bridge-busy reset paths.
