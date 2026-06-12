# Research: sources/linux/drivers/input/rmi4/rmi_i2c.c

## Purpose
Implements the I2C transport for Synaptics RMI4 devices. It adapts 16-bit RMI register accesses to I2C transfers, manages page selection, powers regulators, and registers the generic RMI transport device.

## Important APIs/Data Structures
`struct rmi_i2c_xport` wraps `struct rmi_transport_dev`, the `i2c_client`, page mutex/current page, dynamic transmit buffer, regulator supplies, and startup delay. `rmi_i2c_ops` provides `read_block` and `write_block` callbacks to the RMI core.

## Control Flow
Probe allocates transport state, copies platform data when not using OF, checks full I2C functionality, gets/enables `vdd` and `vio`, records a cleanup action, reads optional startup delay, initializes page state, sets page 0, and registers the RMI transport. Writes lock the page mutex, grow the transmit buffer if needed, set the RMI page when the high address byte changes, and send address-plus-data. Reads similarly set page and perform a two-message I2C transfer. Suspend/resume paths call RMI driver suspend/resume and disable/enable regulators.

## Dependencies
Depends on Linux I2C APIs, regulator bulk APIs, device tree matching (`syna,rmi4-i2c`), RMI transport registration, and RMI driver PM callbacks.

## Integration Points
The `i2c_driver` named `rmi4_i2c` binds by I2C ID or OF compatible and registers `proto_name = "i2c"`. The RMI core uses the transport ops for all function register access and receives IRQ/platform data through `xport.pdata`.

## Risks
All register accesses share one page-select register protected by a mutex; missing locking would corrupt transactions. Power sequencing depends on regulator availability and optional startup delay. Suspend warning messages say "resume" in some failure paths, which may confuse logs. Dynamic transmit buffer resizing must handle allocation failures without leaving stale sizes.

## Test/Build Signals
Build signals include `module_i2c_driver(rmi_i2c_driver)`, OF match table, and `rmi_i2c_ops`. Runtime tests should cover page changes across 0x100 boundaries, regulator probe/suspend/resume sequencing, startup delay, transfer short-count handling, and transport registration cleanup.
