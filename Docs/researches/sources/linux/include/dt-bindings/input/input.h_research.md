# Research: sources/linux/include/dt-bindings/input/input.h

## Purpose
This header supplies `device-tree input binding constants and encoding helpers` for input device bindings. It is intended for device-tree sources that need stable key, event, matrix, haptic, touchscreen, or GPIO-key constants.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_INPUT_INPUT_H`.
- Includes: `linux-event-codes.h`.
- Public macro surface: 0 object-like constants and 1 function-like helper macros.
- Representative macros: `MATRIX_KEY(row, col, code)`.
- Helper macros encode structured cells or derived IDs: `MATRIX_KEY(row, col, code)`.

## Control flow
There is no runtime control flow; this is a preprocessor-only binding header. The only executable-looking behavior is macro expansion at DTS preprocessing or C compile time. Function-like macros combine their arguments with bit shifts, masks, arithmetic, or token pasting to produce the integer cell consumed by the relevant subsystem.

## Dependencies
The direct dependency set is deliberately small: `linux-event-codes.h`. Those includes provide shared flag or event definitions that this binding reuses, while all other constants in this file are local macro definitions.

## Integration points
Input device bindings use these constants in keymaps, GPIO key descriptors, touchscreen properties, keyboard matrices, or haptic effect settings. Drivers pass the resulting values to the Linux input subsystem as event codes, switch codes, LED codes, or device-specific options.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Input constants are externally visible through evdev semantics; wrong codes can remap keys, switches, LEDs, or haptic effects without obvious build failures.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. Build signals should also confirm that the referenced include path(s) resolve in the kernel UAPI/dt-bindings include search path. For input bindings, compile representative keymap or device nodes and verify the driver reports the intended evdev codes. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
