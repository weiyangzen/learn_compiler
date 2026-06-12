# Research: sources/linux/drivers/reset/hisilicon/reset-hi3660.c

## Purpose
This file implements the HiSilicon Hi3660 reset controller. It writes assert and deassert masks to syscon registers selected by two-cell reset specifiers.

## Important APIs/data structures
`struct hi3660_reset_controller` contains `reset_controller_dev` and a regmap. `hi3660_reset_xlate()` encodes device-tree offset and bit as `(offset << 8) | bit`. `hi3660_reset_ops` provides reset, assert, and deassert callbacks.

## Control flow
Probe allocates state, looks up a reset syscon regmap through `hisilicon,rst-syscon` or deprecated `hisi,rst-syscon`, fills reset-controller fields, and registers the provider. Operation callbacks decode offset and bit; assert writes to the base offset, deassert writes to `offset + 4`, and reset performs assert followed by deassert.

## Dependencies
The driver depends on OF, platform bus, syscon/regmap, and reset-controller APIs. It registers via `arch_initcall`.

## Integration points
The OF compatible is `hisilicon,hi3660-reset`. Device-tree reset specifiers use two cells for register offset and bit.

## Risks
There is no explicit range check in `hi3660_reset_xlate()`, so binding correctness is important. Manual `reset_controller_register()` is used instead of devm registration. The source uses a comma after `rc->rst.ops = &hi3660_reset_ops`, which is valid C but visually easy to misread.

## Test/build signals
Built by `CONFIG_COMMON_RESET_HI3660`. Runtime probe depends on a valid reset syscon phandle and platform-device registration during early init.
