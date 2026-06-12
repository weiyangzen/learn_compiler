# Research: sources/linux/drivers/i2c/busses/i2c-simtec.c

## Purpose
This file implements a simple Simtec generic I2C controller using the Linux bit-banging I2C algorithm. The hardware exposes a small MMIO register where writes drive SDA/SCL and reads sample their state.

## Important APIs/Data Structures
`struct simtec_i2c_data` stores the reserved I/O resource, mapped register, adapter, and `i2c_algo_bit_data`. Bit callbacks `simtec_i2c_setsda()`, `simtec_i2c_setscl()`, `simtec_i2c_getsda()`, and `simtec_i2c_getscl()` implement the physical line operations. The bit algorithm is configured with a 20 microsecond delay and one-second timeout.

## Control Flow
Probe allocates private state, stores it as platform data, obtains the MMIO resource, reserves and maps it, initializes the adapter and bit-algorithm callbacks, then registers the bus with `i2c_bit_add_bus()`. Remove unregisters the adapter, unmaps the register, releases the memory region, and frees state.

## Dependencies
The driver depends on platform devices, resource reservation, MMIO byte accessors, the I2C core, and `i2c-algo-bit`. It has no interrupts, clocks, device-tree matching, runtime PM, or hardware FIFO logic.

## Integration Points
The platform driver name and alias are `"simtec-i2c"`. The bit-algorithm adapter is registered as a normal I2C bus, with `adap.algo_data` pointing to the `i2c_algo_bit_data` structure and `bit.data` pointing back to private state.

## Risks
Resource management is manual rather than devm-based, so error and remove paths must stay balanced. The hardware protocol is minimal: a single register controls and reports both lines, so incorrect bit definitions break the bus. Timing is fixed by `udelay = 20`, with no firmware or platform override. There is no bus recovery beyond what the bit algorithm can do using the callbacks.

## Test/Build Signals
Build registration is `module_platform_driver(simtec_i2c_driver)` with `MODULE_ALIAS("platform:simtec-i2c")`. Tests should cover probe error unwinding for missing resource, busy region, mapping failure, successful bit-bus registration, line set/get behavior, and remove cleanup.
