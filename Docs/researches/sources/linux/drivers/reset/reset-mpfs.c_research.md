# Research: sources/linux/drivers/reset/reset-mpfs.c

## Purpose
This file implements reset control for Microchip PolarFire SoC peripheral resets. It supports both an MFD/platform-device path and an auxiliary-bus registration path used by the clock driver.

## Important APIs/data structures
`struct mpfs_reset` stores a regmap and `reset_controller_dev`. `MPFS_PERIPH_OFFSET`, `MPFS_NUM_RESETS`, and `REG_SUBBLK_RESET_CR` define the reset ID range and register. `mpfs_reset_ops` supports assert, deassert, status, and pulse reset.

## Control flow
Assert/deassert set or clear reset bits in the sub-block reset register. Reset asserts, sleeps briefly, then deasserts. Custom OF translation subtracts the peripheral reset offset after validating the input index. Platform probe obtains the parent syscon regmap; auxiliary probe receives a regmap through platform data. `mpfs_reset_controller_register()` exports an auxiliary-device registration helper for the clock driver.

## Dependencies
The driver depends on regmap, MFD/syscon helpers, auxiliary bus, platform bus, sleep helpers, and reset-controller APIs.

## Integration points
The platform driver name is `mpfs-reset`; the auxiliary ID is `clk_mpfs.reset-mpfs`. The exported helper is in namespace `MCHP_CLK_MPFS`.

## Risks
Reset IDs are offset relative to `CLK_ENVM`, so translation errors can shift every exposed line. The auxiliary helper stores the regmap as platform data and relies on the caller's lifetime.

## Test/build signals
Built by `CONFIG_RESET_POLARFIRE_SOC`, which selects `AUXILIARY_BUS`. Build/link success requires namespace import by callers of `mpfs_reset_controller_register()`.
