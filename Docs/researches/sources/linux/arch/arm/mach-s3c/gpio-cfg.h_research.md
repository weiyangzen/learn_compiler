# Research: sources/linux/arch/arm/mach-s3c/gpio-cfg.h

## Purpose
Defines the public Samsung GPIO configuration API used by board and core code to set pin function and pull state.

## Important APIs/Data Structures
- `struct samsung_gpio_cfg` holds per-bank callbacks and the external-interrupt configuration code.
- Macros `S3C_GPIO_SPECIAL()`, `S3C_GPIO_INPUT`, `S3C_GPIO_OUTPUT`, and `S3C_GPIO_SFN(x)` encode generic function-selection requests.
- Pull-state constants are `S3C_GPIO_PULL_NONE`, `S3C_GPIO_PULL_DOWN`, and `S3C_GPIO_PULL_UP`.
- Declares `s3c_gpio_cfgpin()`, `s3c_gpio_cfgpin_range()`, `s3c_gpio_setpull()`, and `s3c_gpio_cfgall_range()`.
- `s3c_gpio_cfgrange_nopull()` is a convenience inline for batch function setup with no pulls.

## Control Flow
This header mainly declares interfaces. Runtime flow is implemented in `gpio-samsung.c`, where the exported helpers locate the right bank and call the per-bank callbacks described here.

## Dependencies
Depends on `linux/types.h` and on the local `struct samsung_gpio_chip` forward declaration.

## Integration Points
Used by machine files, peripheral setup helpers, and the core GPIO implementation. It is the public front door to Samsung pinmux/pull control in this directory.

## Risks
The API supports both generic and already-shifted configuration values for compatibility. That flexibility makes misuse easier and can hide bad call sites.

## Test/Build Signals
Build coverage comes from many users. Runtime signals are correct pinmux and pull behavior when callers use the exported helpers.
