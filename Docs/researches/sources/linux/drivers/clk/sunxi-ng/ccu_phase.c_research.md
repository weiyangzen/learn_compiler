# Research: sources/linux/drivers/clk/sunxi-ng/ccu_phase.c

## Purpose
This file implements phase control for SUNXI CCU phase clocks by translating between register delay fields and degree offsets derived from the parent/grandparent rate ratio.

## Important APIs/Data Structures
- `ccu_phase_get_phase()` reads the delay field and converts it to degrees.
- `ccu_phase_set_phase()` performs the inverse conversion and writes the delay field.
- `ccu_phase_ops` exports `.get_phase` and `.set_phase`.

## Control Flow
- Both paths read the parent clock and its parent to derive the divider ratio.
- A zero delay field is treated specially as 180 degrees.
- Non-180 degree requests are quantized to `360 / parent_div` steps.
- Register updates are serialized with the shared CCU lock.

## Dependencies
- Linux clock-provider, MMIO, and spinlock helpers.
- Local `ccu_phase.h`.

## Integration Points
- Used by SoC-specific MMC and display-related phase clocks in the modern CCU drivers.
- Assumes the parent is a divider fed by a higher-rate grandparent, mirroring the phase-model comments.

## Risks
- The 180-degree special case is hardware-specific and non-obvious.
- Degree resolution depends entirely on the active divider ratio, so phase requests are quantized and can move as clock rates change.

## Test/Build Signals
- Build signal is exported `ccu_phase_ops`.
- Runtime signals are consistent get/set behavior across rate changes and expected quantization of requested phases.
