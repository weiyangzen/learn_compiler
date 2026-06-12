# Research: sources/linux/drivers/i2c/algos/i2c-algo-bit.c

## Purpose
This file implements the generic bit-banged I2C algorithm. Adapter drivers provide callbacks to set and sample SDA/SCL, and this algorithm generates I2C start, stop, address, read, write, ACK, NAK, repeated-start, and SMBus-emulation behavior in software.

## Important APIs/Data Structures
The central data structure is `struct i2c_algo_bit_data`, supplied as `i2c_adapter.algo_data`. It provides `setsda`, `setscl`, optional `getsda`, optional `getscl`, timing fields, and optional `pre_xfer`/`post_xfer` hooks. Exported integration points are `i2c_bit_algo`, `i2c_bit_add_bus()`, and `i2c_bit_add_numbered_bus()`. The file also defines a no-clock-stretch quirk when `getscl` is missing.

## Control Flow
`bit_xfer()` wraps the transaction with optional pre/post hooks, emits an initial START, iterates messages, handles repeated START or forced STOP/START, sends addresses through `bit_doAddress()`, then dispatches to `sendbytes()` or `readbytes()`. `i2c_outb()` clocks one byte and samples ACK; `i2c_inb()` clocks one byte in. `readbytes()` handles `I2C_M_RECV_LEN` block length expansion. All paths end with STOP on bailout.

## Dependencies
The implementation depends on the I2C core, jiffies timeouts, udelay timing, adapter callbacks, and optional `DEBUG` logging from `CONFIG_I2C_DEBUG_ALGO`.

## Integration Points
Hardware drivers call the exported add-bus helpers after filling adapter metadata and bit callbacks. The Acorn IOC driver in this work item is one direct consumer.

## Risks
Adapters without `getsda` cannot read, and adapters without `getscl` cannot detect clock stretching. Arbitration is marked as a FIXME, so multi-master robustness is limited. Timing depends on callback behavior and `udelay`, making slow or sleeping GPIO implementations risky.

## Test/Build Signals
Enable `CONFIG_I2C_ALGOBIT` and at least one bit-banged bus user. Runtime signals include `bit_test=1` or `bit_test=2` bus-line diagnostics, warnings for write-only SDA/SCL, successful registration through `i2c_add_adapter()`, and transfer results matching message counts.
