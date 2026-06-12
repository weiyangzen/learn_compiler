# Research: sources/linux/drivers/dpll/zl3073x/flash.h

## Purpose
This header publishes the low-level flash-mode and flash-programming API used by higher-level devlink and firmware-loading code.

## Important APIs/Data Structures
It declares mode transition functions `zl3073x_flash_mode_enter()` and `zl3073x_flash_mode_leave()`, plus programming functions `zl3073x_flash_page()`, `zl3073x_flash_page_copy()`, and `zl3073x_flash_sectors()`.

## Control Flow
The header contributes no runtime behavior, but it marks the expected layering: callers enter flash mode, perform one or more flash operations, then leave flash mode.

## Dependencies
It depends on forward declarations for `struct zl3073x_dev` and `struct netlink_ext_ack`, and on size-related kernel types.

## Integration Points
`fw.c` uses the page/sector helpers according to component metadata, while `devlink.c` uses the mode transition helpers around the full update workflow.

## Risks
Because the API is low-level, incorrect call ordering by users would be dangerous. The header itself is simple; the main risk is misuse rather than declaration complexity.

## Test/Build Signals
Compile and link success with `fw.c` and `devlink.c` are the main build signals. Runtime validation comes from successful flash updates.
