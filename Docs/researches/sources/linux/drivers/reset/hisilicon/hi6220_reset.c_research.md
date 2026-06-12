# Research: sources/linux/drivers/reset/hisilicon/hi6220_reset.c

## Purpose
This file implements reset controllers for HiSilicon Hi6220 sysctrl, mediactrl, and always-on control blocks. It exposes peripheral, media, and AO reset operations through the reset framework.

## Important APIs/data structures
`enum hi6220_reset_ctrl_type` selects `PERIPHERAL`, `MEDIA`, or `AO` behavior. `struct hi6220_reset_data` stores `reset_controller_dev` plus a regmap. Separate `reset_control_ops` tables implement peripheral, media, and AO assert/deassert sequences.

## Control flow
Probe selects the controller type from OF match data, obtains a syscon regmap from the matched node, assigns the appropriate ops and reset count, and registers the reset controller. Peripheral resets derive bank and bit from the reset ID. AO assert/deassert writes reset, isolation, and clock control registers in vendor-compatible order.

## Dependencies
The driver depends on platform bus, OF match data, syscon/regmap, and reset-controller APIs. It registers at `postcore_initcall`.

## Integration points
OF compatibles are `hisilicon,hi6220-sysctrl`, `hisilicon,hi6220-mediactrl`, and `hisilicon,hi6220-aoctrl`. Consumers use standard reset phandles against these provider nodes.

## Risks
The peripheral reset ID encodes bank and offset, with `PERIPH_MAX_INDEX` much larger than the number of physical bits in one register. Incorrect device-tree IDs can address unintended bank offsets. AO ordering intentionally follows vendor code even though a comment notes an alternate isolation/clock sequence was suggested.

## Test/build signals
Built by `CONFIG_COMMON_RESET_HI6220`. Probe success requires the matched node to be usable as a syscon regmap; no devm reset-controller registration is used, so unregister behavior depends on platform-driver lifetime.
