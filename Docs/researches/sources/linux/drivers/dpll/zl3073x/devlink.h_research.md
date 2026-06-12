# Research: sources/linux/drivers/dpll/zl3073x/devlink.h

## Purpose
This header declares the small devlink-facing API shared across the ZL3073x driver.

## Important APIs/Data Structures
It exports `zl3073x_devm_alloc()`, `zl3073x_devlink_register()`, and `zl3073x_devlink_flash_notify()`. No additional structures are defined here beyond a forward declaration of `struct zl3073x_dev`.

## Control Flow
The control flow is external: probe wrappers allocate the shared device object through `zl3073x_devm_alloc()`, `core.c` registers devlink, and flash-related code sends status updates through `zl3073x_devlink_flash_notify()`.

## Dependencies
It depends on `struct device` and `u32` being visible from callers’ include chains, and on the implementation in `devlink.c`.

## Integration Points
This header is included by `core.c`, `flash.c`, and bus wrappers. It is the contract boundary that keeps devlink internals out of unrelated files.

## Risks
The main risk is declaration drift relative to `devlink.c`. Because the API surface is small, mismatches would usually be caught immediately at compile time.

## Test/Build Signals
Compile and link success across `core.c`, `flash.c`, and the probe wrappers are the primary signals. Runtime confirmation comes from visible devlink registration and flash-status notifications.
