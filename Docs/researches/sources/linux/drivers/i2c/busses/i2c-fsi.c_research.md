# Research: sources/linux/drivers/i2c/busses/i2c-fsi.c

## Purpose

`i2c-fsi.c` implements an I2C master driver for IBM/OpenPOWER FSI-attached I2C engines. One FSI engine can expose multiple downstream I2C ports; the driver registers a separate `struct i2c_adapter` for each available port and multiplexes access through the shared FSI register block.

## Important APIs and Data Structures

- `struct fsi_i2c_ctrl` owns the underlying `struct fsi_device`, the discovered FIFO size, a list of registered ports, and a mutex serializing all transfers through the shared engine.
- `struct fsi_i2c_port` binds one hardware port to one Linux I2C adapter and tracks the in-flight byte count in `xfrd`.
- `fsi_i2c_read_reg()` and `fsi_i2c_write_reg()` wrap FSI big-endian register access.
- `fsi_i2c_algorithm` exposes `.xfer = fsi_i2c_xfer` and `.functionality = fsi_i2c_functionality`.
- `fsi_i2c_bus_recovery_info` wires generic SCL recovery to diagnostic-mode SCL/SDA get/set helpers.

## Control Flow

Probe initializes the FSI engine, reads `I2C_FSI_STAT` to discover the number of ports, finds each matching child OF node by `reg`, allocates an `fsi_i2c_port`, and registers one adapter per enabled port. Transfers lock the shared controller, select the target port in `I2C_FSI_MODE`, issue a command with start/address/length/stop bits, and poll `I2C_FSI_STAT` until data is requested, command completion arrives, an error appears, or the adapter timeout expires. FIFO helpers move bytes in FSI-sized chunks up to four bytes, avoiding three-byte operations by using two-byte access.

Error handling maps controller status to Linux errno values. `fsi_i2c_abort()` resets the engine, performs bus recovery if SDA is stuck low, and may issue a final STOP command unless the original status makes that unsafe. Port changes reset engine errors to avoid stale state crossing between adapters.

## Dependencies

The driver depends on the FSI bus API, OF child nodes for per-port exposure, Linux I2C core APIs, jiffies/timeouts, mutex/list/slab helpers, and bitfield helpers for register encoding. Kconfig builds it as `CONFIG_I2C_FSI`, dependent on `FSI`, and the Makefile emits `i2c-fsi.o`.

## Integration Points

It integrates as an `fsi_driver` with engine ID `FSI_ENGID_I2C`, registers regular I2C adapters with OF nodes inherited from port children, and exposes bus recovery through the I2C core. Downstream I2C clients bind to the per-port adapters, while all hardware access is still serialized through the single FSI engine.

## Risks

The polling path depends on correct timeout arithmetic and status-bit interpretation. FIFO sizing comes from hardware extended status and is used to derive watermarks, so invalid hardware state could lead to poor transfer behavior. Multi-port operation depends on the controller mutex and port select reset; missing serialization would corrupt transfers. Recovery intentionally ignores some errors during forced reset, so repeated stuck-bus conditions may surface as generic timeouts or protocol failures.

## Test and Build Signals

Build coverage comes from enabling `CONFIG_I2C_FSI` with `FSI`. Runtime smoke signals include adapter registration for all enabled child ports, successful `i2cdetect`/SMBus emulation through those adapters, and exercised recovery by forcing SDA/SCL faults. Useful negative tests include NACK mapping to `-ENXIO`, arbitration loss mapping to `-EAGAIN`, timeout on a nonresponsive bus, and repeated transfers across different ports.
