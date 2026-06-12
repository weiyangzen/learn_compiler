# Research: sources/linux/drivers/accessibility/speakup/spk_priv_keyinfo.h

## Purpose
- Defines Speakup's private command-key namespace, edit-function IDs, and the encoded increment/decrement key assignments used by the core keymap parser.
- It is the symbolic bridge between keymap data and the command dispatcher in `main.c`.

## Important APIs/Data Structures
- Important constants are the command IDs from `SPEAKUP_GOTO` through `READ_ALL_DOC`, the sentinel `SPKUP_MAX_FUNC`, the `SPK_KEY` marker, and the `VAR_START`-based encodings for variable increment/decrement keys such as `RATE_INC` and `PITCH_DEC`.
- The header also publishes ordering markers like `FIRST_SYNTH_VAR`, `FIRST_EDIT_BITS`, and `FIRST_SET_VAR`, which the core uses to decode command ranges and variable-control keys.

## Control Flow
- There is no executable logic here, but the values directly drive runtime dispatch: `main.c`'s `spkup_handler[]` array and `inc_dec_var()` depend on these numeric IDs and on the documented ordering constraints.
- The generated keymap tooling and parser also compile these constants into the serialized keymap format, so changing them changes both build-time and runtime behavior.

## Dependencies
- Depends conceptually on `enum var_id_t` in `spk_types.h` and on the handler ordering in `main.c`, even though the dependency is only enforced by comments and arithmetic.
- It is also consumed by the `makemapdata.c` generator, which expects recognizably simple `#define` forms when deriving symbolic key tables.

## Integration Points
- This file is the internal ABI between the Speakup keymap, the keymap generator, and the core keyboard-command dispatcher.
- It is especially important for variable adjustment keys because their numeric layout must remain synchronized with the ordering of `var_id_t` and the decoding logic in `inc_dec_var()`.

## Risks
- The main risk is silent desynchronization: reordering commands or variables here without updating `main.c`, the generated keymap, and related comments can make key presses trigger the wrong action while still compiling cleanly.
- Because many values are just sequential hex constants, accidental duplication or gap changes are easy to introduce during maintenance.

## Test/Build Signals
- Build confidence is mostly indirect: `main.c` must still compile and the generator tooling must still emit sensible key tables using these constants.
- Runtime confidence comes from review-command keys and variable-adjustment keys invoking the intended handlers after the default keymap is loaded.
