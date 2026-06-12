# Research: sources/linux/drivers/accessibility/speakup/main.c

## Purpose
- Holds the core Speakup console-review engine: it tracks per-console review state, intercepts keyboard and VT events, translates screen contents into spoken output, and owns module initialization, teardown, and global configuration.
- The file is effectively the subsystem coordinator for screen review commands, cursor tracking, read-all mode, speech buffering, cut/paste integration, and registration of generic Speakup variables.

## Important APIs/Data Structures
- Important exported routines include `spk_set_key_info()`, `spk_reset_default_chars()`, `spk_reset_default_chartab()`, and the module lifecycle hooks `speakup_init()`/`speakup_exit()`.
- Core data structures are `speakup_console[]` with `struct st_spk_t` per-console review state, `spk_vars[]` for core tunables, the `spkup_handler[]` dispatch table for Speakup commands, the keyboard/VT notifier blocks, and the cursor/read-all timer state.

## Control Flow
- Module init initializes i18n tables, default character and chartab data, registers core and timer variables, loads the default keymap, allocates per-console review state, creates the sysfs tree, registers the Speakup line discipline and `/dev/synth` bridge, installs keyboard and VT notifiers, and starts the dedicated `speakup_thread()` worker.
- At runtime keyboard events flow through `keyboard_notifier_call()`: Speakup-specific keys are decoded by `speakup_key()`, review commands dispatch through `do_spkup()`, cursor and read-all modes are timer driven, and VT writes/updates feed `speakup_con_write()`, `speakup_bs()`, and `speakup_con_update()` so ordinary console output is turned into buffered speech.

## Dependencies
- Depends heavily on VT internals, keyboard notifier APIs, the fake virtual keyboard helper, console selection support, the i18n subsystem, and the synth/transport helpers declared in `spk_priv.h` and `speakup.h`.
- It assumes the speech backend implements the `spk_synth` contract correctly, since review commands ultimately call buffering and flush helpers that run in the background speech thread.

## Integration Points
- This is the central integration point for the entire `speakup` directory: `kobjects.c` surfaces its variables, `selection.c` services cut/paste commands, transport backends drain the speech buffer it fills, and synth modules depend on the globals and helper callbacks declared here.
- All user-visible behavior such as key echo, punctuation policy, phonetic reading, read-all, highlight tracking, and per-console window silencing is orchestrated from this file.

## Risks
- The file manages substantial shared mutable state across notifier callbacks, timers, a worker thread, and multiple consoles, so subtle locking or ordering mistakes can cause dropped speech, stale cursor state, or mode-machine bugs that only appear under real console interaction.
- Several paths use fixed-size static buffers and complex command-state transitions, especially word/sentence extraction and read-all navigation, which raises regression risk when changing enum ordering, keymap encodings, or variable IDs.

## Test/Build Signals
- Strong runtime signals are successful `speakup` module initialization logs, creation of the speech thread, working review commands, and expected notifier-driven speech behavior on live VTs.
- Build signals include successful registration of the notifiers, variables, and sysfs objects, plus matching enum/value conventions between this file and `spk_priv_keyinfo.h` and the generated keymap.
