# Research: sources/linux/drivers/media/pci/pt3/pt3_i2c.c

## Purpose
This file implements the PT3 custom I2C command engine. It translates Linux I2C messages into compact nibble-coded commands stored in internal memory, starts FPGA I2C sequences, waits for completion, copies read data back, and exposes hidden ROM init sequences for demods and terrestrial tuners.

## Important APIs/Data Structures
- `pt3_i2c_master_xfer()` is the I2C adapter transfer implementation.
- `pt3_i2c_functionality()` advertises basic I2C support.
- `pt3_i2c_reset()` resets the hardware I2C sequencer.
- `pt3_init_all_demods()` and `pt3_init_all_mxl301rf()` run ROM-resident initialization command streams.
- `struct pt3_i2cbuf` stores translated command bytes and command count.

## Control Flow
`translate()` emits start/address/read/write/stop/end commands for each `i2c_msg`. The master transfer rejects `I2C_M_RECV_LEN`, copies translated commands into BAR2 internal memory, starts the normal command stream through `REG_I2C_W`, waits until the sequence stops running, checks error bits, then copies read bytes from internal memory back into message buffers. ROM init helpers call the same send path with fixed firmware addresses.

## Dependencies
The file depends on PT3 register definitions and board structures from `pt3.h`, Linux I2C APIs, MMIO helpers, and delay functions.

## Integration Points
`pt3.c` registers this algorithm in its `i2c_adapter`, uses `pt3_i2c_reset()` before frontend init, and calls the ROM init helpers in `pt3_fe_init()`. Frontend and tuner module probes use this adapter for all board I2C traffic.

## Risks
The command buffer size is fixed and `cmdbuf_add()` silently stops storing bytes beyond `PT3_I2C_MAX` while still incrementing command count, so oversized transfers could produce truncated command streams. Error reporting is generic `-EIO`. Hidden ROM command addresses are hardware/firmware contracts and cannot be validated by source alone.

## Test/Build Signals
Runtime success is visible through successful demod/tuner module probes and frontend initialization. Failure signals include "prev. transaction stalled", "failed" from `send_i2c_cmd()`, and explicit warnings for unsupported `I2C_M_RECV_LEN`.
