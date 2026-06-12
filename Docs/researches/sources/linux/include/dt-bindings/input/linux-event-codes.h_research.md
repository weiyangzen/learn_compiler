# Research: sources/linux/include/dt-bindings/input/linux-event-codes.h

## Purpose
This header supplies `linux input event, key, switch, led, sound, repeat, force-feedback, and property codes` for input device bindings. It is intended for device-tree sources that need stable key, event, matrix, haptic, touchscreen, or GPIO-key constants.

## Important APIs/data structures
- Include guard: `_UAPI_INPUT_EVENT_CODES_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 795 object-like constants and 0 function-like helper macros.
- Dominant macro families: `KEY` (527), `BTN` (123), `ABS` (46), `SW` (21), `REL` (15), `EV` (14).
- Numeric assignments: 769 constants parse as direct decimal/hex values, spanning `0` through `767`.
- Representative macros: `INPUT_PROP_POINTER = 0x00	/* needs a pointer */`, `INPUT_PROP_DIRECT = 0x01	/* direct input devices */`, `INPUT_PROP_BUTTONPAD = 0x02	/* has button(s) under pad */`, `INPUT_PROP_SEMI_MT = 0x03	/* touch rectangle only */`, `INPUT_PROP_TOPBUTTONPAD = 0x04	/* softbuttons at top of pad */`, `INPUT_PROP_POINTING_STICK = 0x05	/* is a pointing stick */`, `INPUT_PROP_ACCELEROMETER = 0x06	/* has accelerometer */`, `INPUT_PROP_PRESSUREPAD = 0x07	/* pressure triggers clicks */`.

## Control flow
There is no runtime control flow. The header is a flat table of symbolic constants; consumers select a macro in DTS/C source, the preprocessor substitutes the numeric value, and the kernel binding parser or driver later interprets that value.

## Dependencies
The file has no direct includes, so its only dependency is the C preprocessor/device-tree preprocessing environment that expands macros before dtc or C compilation.

## Integration points
Input device bindings use these constants in keymaps, GPIO key descriptors, touchscreen properties, keyboard matrices, or haptic effect settings. Drivers pass the resulting values to the Linux input subsystem as event codes, switch codes, LED codes, or device-specific options.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Input constants are externally visible through evdev semantics; wrong codes can remap keys, switches, LEDs, or haptic effects without obvious build failures. The large macro count increases review risk; automated checks for duplicate values within each expected namespace are useful before changing it.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. For input bindings, compile representative keymap or device nodes and verify the driver reports the intended evdev codes. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
