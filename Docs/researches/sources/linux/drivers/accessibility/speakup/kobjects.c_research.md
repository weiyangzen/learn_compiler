# Research: sources/linux/drivers/accessibility/speakup/kobjects.c

## Purpose
- Implements Speakup's sysfs surface under `/sys/accessibility/speakup`, exposing mutable runtime state such as the active synth, keymap, punctuation tables, character descriptions, generic variables, and i18n message groups.
- It also provides the shared `spk_var_show()` and `spk_var_store()` helpers that individual synthesizer modules reuse for their own per-synth attribute groups.

## Important APIs/Data Structures
- Key entry points are `chars_chartab_show/store()`, `keymap_show/store()`, `silent_store()`, `synth_show/store()`, `synth_direct_store()`, `punc_show/store()`, `message_show/store()`, `speakup_kobj_init()`, and `speakup_kobj_exit()`.
- Important data structures are the `main_attr_group` and `i18n_attr_group` sysfs groups, the exported `spk_var_show()`/`spk_var_store()` callbacks, and the global `speakup_kobj` handle created below the top-level `accessibility` kobject.

## Control Flow
- Initialization creates `/sys/accessibility/speakup`, installs the main and `i18n` attribute groups, and leaves the rest of the file acting as a parser/formatter layer for sysfs reads and writes.
- Write handlers decode user text, take `speakup_info.spinlock` when mutating live tables, delegate to helpers such as `spk_set_key_info()`, `spk_set_num_var()`, `spk_set_string_var()`, `spk_set_mask_bits()`, `spk_msg_set()`, or `synth_init()`, and optionally reset state to defaults when users pass `d`/`r` style reset commands.

## Dependencies
- Depends on kernel kobject/sysfs infrastructure, string unescaping helpers, allocation APIs, and the Speakup globals and helper routines declared in `speakup.h`, `spk_priv.h`, and the i18n layer.
- It assumes the var registry, character tables, punctuation masks, keymap buffer, and message groups are already initialized by `main.c` before users interact with the sysfs files.

## Integration Points
- This file is the main operator-facing control plane for Speakup: synthesizer drivers contribute their own subdirectories, while the core module uses this file for cross-driver settings such as review punctuation, key bindings, and translated messages.
- Because `spk_var_show()` and `spk_var_store()` are exported, every synth module that declares `struct kobj_attribute` entries for its variables is coupled to the parsing rules defined here.

## Risks
- Several store paths cast away `const` and edit the provided buffer in place after `string_unescape_any_inplace()`, so the code relies on sysfs write semantics and careful buffer lifetimes rather than immutable input handling.
- User-controlled parsers are hand-rolled and stateful; malformed keymaps, oversize character descriptions, or message index overflows can reset tables or reject updates, and long critical sections under `speakup_info.spinlock` make this a concurrency-sensitive control surface.

## Test/Build Signals
- Successful runtime signal is the presence of `/sys/accessibility/speakup` plus working reads/writes for keymap, punctuation, and per-synth attributes without warnings such as `set key failed` or range errors.
- Build confidence comes from these attribute callbacks matching the registered variable names and i18n groups; otherwise the sysfs files compile but fail at runtime with `-EINVAL` paths and warnings.
