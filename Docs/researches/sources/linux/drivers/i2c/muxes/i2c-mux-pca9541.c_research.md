# Research: sources/linux/drivers/i2c/muxes/i2c-mux-pca9541.c

## Purpose

This I2C client driver supports the NXP PCA9541 two-master I2C bus master selector. It models the shared downstream bus as a single-channel I2C mux that must acquire bus ownership before each transaction and release it afterward.

## Important APIs/Data Structures

- `struct pca9541` stores the PCA9541 client and arbitration timing deadlines.
- Register constants define control and interrupt/status bits for bus ownership, bus-on state, bus initialization, and test/request bits.
- `pca9541_reg_read` and `pca9541_reg_write` use unlocked SMBus byte-data transfers to avoid recursive bus locking.
- `pca9541_arbitrate` implements the datasheet ownership state machine.
- `pca9541_select_chan` loops until arbitration succeeds or the selection timeout expires.
- `pca9541_release_chan` releases ownership after downstream transfers.

## Control Flow

- Probe verifies SMBus byte-data functionality, locks the adapter segment, releases any existing bus ownership, then allocates an `I2C_MUX_ARBITRATOR` mux core with one channel.
- Selection sets an arbitration deadline and repeatedly calls `pca9541_arbitrate`; short waits use `udelay`, longer waits use `msleep`.
- Arbitration reads the control register, handles bus-off, owned-bus, and other-master-owned states, requests ownership through test bits, and can force ownership after timeout with BUSINIT.
- Release reads the control register and writes a value that turns off the bus if this master owns it.
- Remove deletes the single mux adapter.

## Dependencies

- I2C mux core arbitrator mode and I2C client driver infrastructure.
- Parent adapter must support `I2C_FUNC_SMBUS_BYTE_DATA`.
- Jiffies-based timing, microsecond delays, and adapter timeout/retry configuration.
- Optional OF compatible `nxp,pca9541`.

## Integration Points

- Downstream devices bind under the single child adapter created by the mux core.
- The mux core calls select/release around all child adapter transfers, making ownership acquisition transparent to client drivers.
- The driver can coexist with another host using the other PCA9541 master port if both follow the arbitration protocol.

## Risks

- Forcing ownership after timeout can disrupt the other master but is used as a recovery path.
- Register access must remain unlocked because select/release already occur under I2C mux locking.
- The algorithm assumes two masters on different hosts; a single host controlling both masters needs platform-level exclusion.
- Adapter timeout values directly affect arbitration behavior.

## Test/Build Signals

- Build signal: enabled by `CONFIG_I2C_MUX_PCA9541`.
- Probe signal: existing bus ownership is released and one child adapter is registered.
- Runtime signal: successful transfers acquire ownership before parent I2C access and release afterward.
- Negative signal: missing SMBus byte-data support returns `-ENODEV`; selection timeout returns `-ETIMEDOUT`.
