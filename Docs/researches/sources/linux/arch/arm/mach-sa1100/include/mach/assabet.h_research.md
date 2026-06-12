# Research: sources/linux/arch/arm/mach-sa1100/include/mach/assabet.h

## Purpose
This header describes Assabet board-specific control and status wiring layered on top of the generic SA1100 SoC definitions. It exposes configuration-register bits, board-control-register bits, board-status bits, and a `machine_has_neponset()` probe helper.

## Important APIs/Data Structures
Important interfaces are the `ASSABET_SCR_*`, `ASSABET_BCR_*`, and `ASSABET_BSR_*` bit definitions, `SCR_value`, `ASSABET_BCR_frob()`, and convenience wrappers `ASSABET_BCR_set()` and `ASSABET_BCR_clear()`. The `machine_has_neponset()` macro gates daughterboard-specific behavior at compile time and runtime.

## Control Flow
The file itself has no runtime flow, but board code uses its macros to toggle power rails, serial transceivers, LEDs, audio reset, and Neponset detection. The compile-time `CONFIG_ASSABET_NEPONSET` and `CONFIG_SA1100_ASSABET` guards change whether helpers are real calls or no-ops.

## Dependencies
It depends on SA1100 GPIO and address-space definitions from the broader mach-sa1100 headers. The externally defined `SCR_value` and `ASSABET_BCR_frob()` must be supplied by Assabet support code elsewhere.

## Integration Points
The strongest integration point in this subset is `neponset.c`, which includes this header to decide whether the daughterboard exists and to share NCR/BCR concepts with the base board. Serial, audio, and power drivers on Assabet-class systems also consume these constants.

## Risks
Most control bits map directly to power or reset lines, so wrong use can disable devices or hold them in reset. The file also reuses the same BCR bit position for mutually exclusive hardware meanings, which is safe only when callers know the actual attached board variant.

## Test/Build Signals
Build success requires the external symbols to resolve when Assabet support is enabled. Runtime confidence comes from correct Neponset detection, visible LED and backlight control, and stable serial/audio behavior on real hardware.
