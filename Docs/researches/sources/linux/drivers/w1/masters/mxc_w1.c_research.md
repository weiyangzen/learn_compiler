# Research: sources/linux/drivers/w1/masters/mxc_w1.c

## Purpose
This file implements a W1 master for Freescale/NXP MXC 1-Wire hardware. It uses MMIO registers and a module clock to issue reset and touch-bit operations.

## Important APIs/data structures
`struct mxc_w1_device` stores the mapped register base, clock, and `struct w1_bus_master`. Register macros define control, time divider, reset, presence, read status, and write-bit fields. The W1 operations are `mxc_w1_ds2_reset_bus()` and `mxc_w1_ds2_touch_bit()`.

## Control flow
Probe allocates state, gets and enables the clock, computes a divider to approximate a 1 MHz time base, maps registers, software-resets the module, programs the divider, fills the bus master callbacks, stores driver data, and registers the W1 master. Reset writes `RPP`, waits for the reset/presence sequence to finish, and returns presence status. Touch-bit writes a bit-specific control value, waits for the hardware operation to self-clear, and returns sampled read status.

## Dependencies
The driver depends on platform device probing, device tree compatible `"fsl,imx21-owire"`, clock APIs, MMIO byte accessors, microsecond delays, ktime timeouts, and W1 core registration.

## Integration points
Kconfig `W1_MASTER_MXC` selects this object. The W1 core uses the registered reset and touch-bit callbacks for standard bus operations and device discovery.

## Risks
Timing correctness depends on the input clock rate and divider calculation; the driver only warns when the time base is outside the expected range. The callbacks return generic no-presence or low-bit values on timeout because the W1 API does not carry detailed errors. Probe must disable the clock on all registration failures.

## Test/build signals
Build with `CONFIG_W1_MASTER_MXC`. Runtime signals include successful clock enable, no severe time-base warnings, master registration, reset detecting presence, and touch-bit operations completing within timeout.
