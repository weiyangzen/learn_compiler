# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is-i2c.c

## Purpose
This file implements a platform driver that registers a host-visible I2C adapter for the FIMC-IS ISP I2C bus. The actual sensor I2C transfers are performed by FIMC-IS firmware, so the adapter exposes functionality and runtime-PM propagation rather than transfer operations.

## Important APIs/data structures
The local `struct fimc_is_i2c` stores an `i2c_adapter` and the `i2c_isp` clock. The important functions are the platform `probe`/`remove`, runtime/system PM callbacks, and `fimc_is_register_i2c_driver()` / `fimc_is_unregister_i2c_driver()`. The `i2c_algorithm` only implements `.functionality`.

## Control flow
Probe allocates state, gets the `i2c_isp` clock, initializes adapter identity, owner, parent, OF node, and algorithm, enables runtime PM, then calls `i2c_add_adapter()`. After adapter registration it clears `ignore_children` so client device runtime PM propagates upward. Runtime resume enables the clock; runtime suspend disables it. Module-level registration is invoked by FIMC-IS module init.

## Dependencies
It depends on Linux platform driver, I2C core, clock, runtime PM, module, and OF infrastructure. It is built into the `exynos-fimc-is` object list.

## Integration points
`fimc-is.c` registers this driver before registering the main FIMC-IS platform driver. Device-tree nodes compatible with `samsung,exynos4212-i2c-isp` bind here, and sensor child nodes are later parsed by FIMC-IS core.

## Risks
The adapter does not implement transfer callbacks, so ordinary I2C clients expecting host CPU transactions would fail if they attempted transfers. The design relies on firmware-owned sensor communication and PM side effects. Probe comments also note ordering assumptions around client PM calls.

## Test/build signals
Build signals include successful platform-driver registration from FIMC-IS init. Runtime signals include an I2C adapter named `exynos4x12-isp-i2c`, correct runtime PM clock enable/disable, and no attempted host transfers from firmware-managed sensor clients.
