# Research: sources/linux/drivers/accessibility/speakup/keyhelp.c

## Purpose
This file implements Speakup's interactive key-help mode. It maps Speakup functions back to their configured key bindings and speaks either command descriptions or the key combination associated with a requested command.

## Important APIs/Data Structures
- Static tables:
  - `key_offsets[MAXFUNCS]`
  - `key_data[MAXKEYS]`
  - `letter_offsets[26]`
  - `funcvals[]`
  - `masks[]`
- Runtime state:
  - `state_tbl`
  - `cur_item`
  - `nstates`
- Core helpers:
  - `build_key_data()`
  - `say_key(int key)`
  - `help_init()`
  - `spk_handle_help(struct vc_data *vc, u_char type, u_char ch, u_short key)`

## Control Flow
- The first entry into help mode lazily initializes letter offsets from the localized function-name table via `help_init()`.
- When the Speakup help command is triggered, `spk_handle_help()` installs itself as `spk_special_handler`, speaks the help prompt, and rebuilds the key lookup tables from the current generated mapping in `spk_our_keys`.
- `build_key_data()` scans the current key-state table twice: first to count how many bindings each Speakup function has, then to record the actual key/state combinations in reverse-count order so higher keycodes are spoken first.
- During help mode:
  - `SPACE` exits help mode.
  - Latin letters jump to the first command whose localized name starts with that letter.
  - Cursor key types step forward/backward through the function list.
  - Other keys can be described directly by name or resolved to a function and its key combination.
- `say_key()` speaks modifier-state names followed by the localized key name, using the i18n catalog.

## Dependencies
- Speakup runtime globals from `spk_priv.h` and `speakup.h`, especially `spk_our_keys`, `spk_special_handler`, `synth_printf`, and command constants like `SPEAKUP_HELP`.
- Keyboard type constants such as `KT_LATIN`, `KT_CUR`, and `KT_SPKUP`.
- Message catalog APIs from `i18n.c`/`i18n.h` for localized names of states, keys, prompts, and functions.

## Integration Points
- Consumes the generated keymap tables built from `speakupmap.h`, making it the user-facing introspection layer for the keymap generation pipeline.
- Depends on the i18n subsystem for all spoken labels, so localization immediately affects help behavior and alphabetical command jumps.
- Hooks into the broader Speakup command dispatcher through `spk_special_handler`, temporarily taking over key processing while help mode is active.

## Risks
- `letter_offsets` is derived from the first character of localized function names; non-ASCII or unexpected leading characters could make alphabetical navigation fragile.
- Table sizes are fixed (`MAXFUNCS`, `MAXKEYS`), so expanding the function set or key mapping density too far would require coordinated constant updates.
- The code assumes key-name indices line up with the i18n enum ordering and that `spk_our_keys` has the expected packed layout.

## Test/Build Signals
- Included in `speakup-y`, so every Speakup core build contains help-mode support.
- Functional testing should verify entering help mode, exiting with `SPACE`, browsing with cursor keys, and getting correct spoken bindings for configured commands.
- The dependence on generated mapping data means build issues in `genmap`/`speakupmap.h` will surface here as wrong or missing help output rather than compile errors alone.
