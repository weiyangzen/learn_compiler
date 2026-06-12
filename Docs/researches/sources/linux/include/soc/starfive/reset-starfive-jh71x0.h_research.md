# Research: sources/linux/include/soc/starfive/reset-starfive-jh71x0.h

## Purpose
This header defines the auxiliary-device wrapper used by StarFive JH71x0 reset controller support. It carries a mapped reset register base with an auxiliary device object.

## Important APIs/Data Structures
`struct jh71x0_reset_adev` contains `void __iomem *base` and `struct auxiliary_device adev`. The macro `to_jh71x0_reset_adev(_adev)` uses `container_of()` to recover the wrapper from the embedded auxiliary device.

## Control Flow
Auxiliary reset driver code converts the probed auxiliary device to `jh71x0_reset_adev`, then uses `base` for reset register access. This header contains no runtime logic beyond the pointer conversion macro.

## Dependencies
It includes `<linux/auxiliary_bus.h>`, `<linux/compiler_types.h>` for `__iomem`, and `<linux/container_of.h>`.

## Integration Points
It integrates with StarFive JH71x0 clock/reset MFD or auxiliary-device decomposition, where a parent maps registers and child reset drivers receive the wrapper.

## Risks
The conversion macro assumes the exact embedding layout. Passing an unrelated auxiliary device produces an invalid pointer. Register mapping lifetime and synchronization are handled elsewhere.

## Test/Build Signals
Build signals are JH71x0 reset drivers compiling. Runtime signals include successful auxiliary probe, valid base pointer use, and correct reset assert/deassert behavior.
