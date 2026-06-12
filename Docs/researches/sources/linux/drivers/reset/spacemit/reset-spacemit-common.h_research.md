# Research: sources/linux/drivers/reset/spacemit/reset-spacemit-common.h

## Purpose
Defines shared SpacemiT reset descriptor types and the common probe declaration for SoC-specific reset drivers.

## Important APIs/Data Structures
`struct ccu_reset_data` stores register offset plus assert and deassert masks. `struct ccu_reset_controller_data` wraps a descriptor array and count. `struct ccu_reset_controller` embeds the reset controller, descriptor pointer, and regmap. `RESET_DATA()` initializes descriptors.

## Control Flow
The header has no runtime control flow. It establishes the data contract consumed by `reset-spacemit-common.c` and populated by K1/K3 files.

## Dependencies
Includes auxiliary bus, regmap, reset-controller, and Linux integer types.

## Integration Points
SoC-specific SpacemiT reset files include this header to build descriptor tables and expose auxiliary drivers using `spacemit_reset_probe()`.

## Risks
The descriptor model cannot express delays, status bits, or multi-register sequences; SoCs needing those would need an extension. Misordered arrays can desynchronize reset IDs and hardware bits.

## Test/Build Signals
Build validation is successful compilation of common, K1, and K3 reset drivers using the shared structures and macro.
