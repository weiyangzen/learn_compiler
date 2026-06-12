# Research: sources/linux/include/linux/mfd/lochnagar.h

## Purpose
This header defines the shared Cirrus Logic Lochnagar board MFD state, board type IDs, common identity/reset registers, device/revision masks, and a configuration update helper.

## Important APIs/Data Structures
`enum lochnagar_type` distinguishes Lochnagar 1, Lochnagar 2, and Lochnagar 2S. `struct lochnagar` stores the device, regmap, detected type, analogue configuration state, and possibly other parent-owned state used by children. Common register macros cover software reset and firmware ID registers. Device and revision masks/shifts decode identity values. `lochnagar_update_config` applies pending configuration changes through the parent.

## Control Flow
The parent identifies board type/revision, initializes regmap, registers type-specific children, and exposes common update behavior. Child drivers call into the shared parent to update analogue or routing configuration consistently.

## Dependencies
It depends on device and regmap types from including code. Type-specific register maps live in `lochnagar1_regs.h` and `lochnagar2_regs.h`.

## Integration Points
Lochnagar audio-routing, clock, pinctrl/GPIO, regulator, and hardware-monitoring children share this common parent state. The board type selects which type-specific register definitions are valid.

## Risks
Using Lochnagar 1 register definitions on Lochnagar 2 hardware, or the reverse, can program unrelated routes. Configuration updates may touch shared analogue routing, so child drivers must coordinate through the parent rather than issuing conflicting raw writes.

## Test/Build Signals
Build signal is compilation of Lochnagar core and child drivers. Runtime signals include valid firmware/device/revision reads, correct type detection, child registration for the detected board, successful `lochnagar_update_config`, and expected audio/GPIO/clock routing behavior.
