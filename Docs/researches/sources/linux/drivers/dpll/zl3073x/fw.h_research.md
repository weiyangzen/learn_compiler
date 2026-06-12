# Research: sources/linux/drivers/dpll/zl3073x/fw.h

## Purpose
This header defines the parsed firmware-bundle representation and declares the public firmware load/free/flash routines for the ZL3073x driver.

## Important APIs/Data Structures
Important types are `enum zl3073x_fw_component_id`, `struct zl3073x_fw_component`, and `struct zl3073x_fw`. The public functions are `zl3073x_fw_load()`, `zl3073x_fw_free()`, and `zl3073x_fw_flash()`.

## Control Flow
The intended flow is allocate/parse with `zl3073x_fw_load()`, program the device with `zl3073x_fw_flash()`, then release memory with `zl3073x_fw_free()`.

## Dependencies
The header depends on forward declarations for `struct zl3073x_dev` and `struct netlink_ext_ack`, plus standard `size_t`.

## Integration Points
`devlink.c` consumes the API end-to-end, and `fw.c` supplies the implementation. The component IDs also implicitly coordinate with the static metadata table in `fw.c`.

## Risks
Changing enum values here without updating `fw.c` would corrupt component routing. Otherwise the header is mainly a data-model declaration.

## Test/Build Signals
Compile-time cohesion between this header and `fw.c` is the main signal. Runtime behavior is visible during devlink flash updates.
