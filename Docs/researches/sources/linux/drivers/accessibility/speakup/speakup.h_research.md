# Research: sources/linux/drivers/accessibility/speakup/speakup.h

## Purpose
- Defines the public Speakup-wide constants, character-classification macros, function prototypes, and extern declarations shared across the core module, transport backends, and synthesizer drivers.
- It is the main cross-file interface header for the subsystem.

## Important APIs/Data Structures
- Important constants include `SPEAKUP_VERSION`, `KEY_MAP_VER`, `MAXVARLEN`, and the bit masks such as `B_ALPHA`, `PUNC`, `WDLM`, `SYNTH_OK`, and related character-class flags.
- Key interfaces are prototypes for synth lifecycle and buffer helpers, variable registration/manipulation helpers, selection helpers, `/dev/synth` support, indexing support, and the many global objects exported from `main.c` such as `synth`, `speakup_console[]`, `spk_characters[]`, and `spk_chartab[]`.

## Control Flow
- The header itself has no control flow, but its macros such as `IS_WDLM()`, `IS_CHAR()`, and `IS_TYPE()` directly influence how review code in `main.c` classifies screen characters and chooses spoken output.
- Its prototype set also shows the subsystem split: the core fills buffers and manages state, while transports and synth drivers implement the lower-level speech path.

## Dependencies
- Depends on `spk_types.h` for shared structures and `i18n.h` for message APIs and enums.
- Many declarations here are only valid after `main.c` has initialized the associated globals, so callers are expected to respect module-lifecycle ordering rather than treat them as always-live services.

## Integration Points
- Nearly every source file in this work item includes this header, making it the top-level contract for cross-module communication inside Speakup.
- Changes to enums such as `var_id_t`, keymap versioning, or global symbol names propagate widely because sysfs handlers, key bindings, and synth modules all depend on those identifiers staying aligned.

## Risks
- The header carries many global variables and ordering-sensitive enums, so subtle changes can break ABI-like internal contracts even when individual files still compile.
- The comment on `enum var_id_t` explicitly warns that generated keymap logic depends on the ordering starting at `SPELL_DELAY`, which makes refactors here particularly risky.

## Test/Build Signals
- The most useful build signal is that all Speakup objects compile and link against the same declarations and enum order.
- Runtime signals are indirect: correct keymap parsing, sysfs variable lookup, punctuation handling, and synth registration all rely on this header's declarations being accurate.
