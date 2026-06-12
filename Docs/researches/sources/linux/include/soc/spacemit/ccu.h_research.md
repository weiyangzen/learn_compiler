# Research: sources/linux/include/soc/spacemit/ccu.h

## Purpose
This header defines the auxiliary-device wrapper for SpacemiT Clock Control Unit reset-controller support. It packages an auxiliary device with the regmap shared by CCU users.

## Important APIs/Data Structures
`struct spacemit_ccu_adev` contains `struct auxiliary_device adev` and `struct regmap *regmap`. `to_spacemit_ccu_adev()` converts a generic `auxiliary_device` pointer to the containing wrapper with `container_of()`.

## Control Flow
Auxiliary driver probe code receives an `auxiliary_device`, calls `to_spacemit_ccu_adev()`, and then accesses the CCU regmap for clock or reset operations. The header itself has no runtime branching.

## Dependencies
It includes `<linux/auxiliary_bus.h>` and `<linux/regmap.h>`. The inline helper relies on `container_of()` being available through included kernel headers.

## Integration Points
It is included by SpacemiT SoC syscon headers and used by auxiliary reset/clock components that share a CCU regmap from a parent device.

## Risks
The conversion helper is only valid for auxiliary devices embedded in `struct spacemit_ccu_adev`. Regmap lifetime and locking are managed outside this header.

## Test/Build Signals
Build signals are SpacemiT clock/reset auxiliary drivers compiling. Runtime signals include successful auxiliary probe, valid regmap access, and correct reset/clock register writes.
