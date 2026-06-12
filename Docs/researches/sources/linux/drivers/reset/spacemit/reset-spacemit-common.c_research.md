# Research: sources/linux/drivers/reset/spacemit/reset-spacemit-common.c

## Purpose
Provides shared SpacemiT auxiliary reset-controller implementation for CCU-backed reset devices.

## Important APIs/Data Structures
Uses `struct ccu_reset_controller`, `struct ccu_reset_controller_data`, and `struct ccu_reset_data` from the local header. Exports `spacemit_reset_probe()` in namespace `RESET_SPACEMIT`.

## Control Flow
Assert/deassert route through `spacemit_reset_update()`, which selects the descriptor by reset ID, combines assert and deassert masks, and writes the requested mask through the CCU regmap. The common probe converts the auxiliary device to a SpacemiT CCU auxiliary object, allocates a controller, stores driver data and regmap, and registers the reset controller.

## Dependencies
Depends on auxiliary bus devices from SpacemiT CCU, regmap, reset-controller core, and `soc/spacemit/ccu.h`.

## Integration Points
K1 and K3 reset drivers use this file as their `.probe` callback and provide SoC-specific descriptor tables through auxiliary device IDs.

## Risks
Descriptor masks must correctly model hardware where assert and deassert may be different bits. The implementation has no status op and assumes reset IDs are valid table indices.

## Test/Build Signals
Build signals include namespace import by SoC drivers. Runtime signals are auxiliary probe execution, parent regmap availability, and expected mask updates for assert/deassert.
