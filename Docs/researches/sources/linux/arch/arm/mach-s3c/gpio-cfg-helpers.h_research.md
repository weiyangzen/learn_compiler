# Research: sources/linux/arch/arm/mach-s3c/gpio-cfg-helpers.h

## Purpose
Defines tiny inline helper wrappers that dispatch Samsung GPIO configuration and pull-setting operations through per-bank function pointers.

## Important APIs/Data Structures
- `samsung_gpio_do_setcfg()` calls `chip->config->set_config`.
- `samsung_gpio_do_setpull()` calls `chip->config->set_pull`.

## Control Flow
No independent flow exists beyond direct function-pointer dispatch. Callers are expected to hold the relevant lock or have interrupts disabled before invoking these helpers.

## Dependencies
Depends on the opaque `struct samsung_gpio_chip` and `samsung_gpio_pull_t` definitions from the local GPIO headers.

## Integration Points
Used by `gpio-samsung.c` as the short, centralized wrappers for per-bank configuration operations.

## Risks
These helpers assume the function pointers are valid. If a bank’s config table is incomplete, the crash point will often be here.

## Test/Build Signals
Compile-time coverage plus successful GPIO configuration calls through `gpio-samsung.c` are the practical signals.
