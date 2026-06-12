# Research: sources/linux/include/dt-bindings/input/gpio-keys.h

## Purpose
This header supplies `device-tree input binding constants and encoding helpers` for input device bindings. It is intended for device-tree sources that need stable key, event, matrix, haptic, touchscreen, or GPIO-key constants.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_GPIO_KEYS_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 3 object-like constants and 0 function-like helper macros.
- Dominant macro families: `EV` (3).
- Numeric assignments: 3 constants parse as direct decimal/hex values, spanning `0` through `2`.
- Representative macros: `EV_ACT_ANY = 0x00	/* asserted or deasserted */`, `EV_ACT_ASSERTED = 0x01	/* asserted */`, `EV_ACT_DEASSERTED = 0x02	/* deasserted */`.

## Control flow
There is no runtime control flow. The header is a flat table of symbolic constants; consumers select a macro in DTS/C source, the preprocessor substitutes the numeric value, and the kernel binding parser or driver later interprets that value.

## Dependencies
The file has no direct includes, so its only dependency is the C preprocessor/device-tree preprocessing environment that expands macros before dtc or C compilation.

## Integration points
Input device bindings use these constants in keymaps, GPIO key descriptors, touchscreen properties, keyboard matrices, or haptic effect settings. Drivers pass the resulting values to the Linux input subsystem as event codes, switch codes, LED codes, or device-specific options.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Input constants are externally visible through evdev semantics; wrong codes can remap keys, switches, LEDs, or haptic effects without obvious build failures.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. For input bindings, compile representative keymap or device nodes and verify the driver reports the intended evdev codes. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
