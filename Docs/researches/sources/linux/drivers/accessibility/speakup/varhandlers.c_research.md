# Research: sources/linux/drivers/accessibility/speakup/varhandlers.c

## Purpose
This file defines Speakup's variable registry and the handlers that translate user-visible setting changes into internal state and synthesizer output. It is the central dispatch for numeric, time, string, punctuation-mask, and chartab-related configuration.

## Important APIs/Data Structures
`var_headers[]` is the static catalog mapping names to `var_id`, type, backing storage, and optional string pointers. `var_ptrs[MAXVARS]` becomes the active lookup table after first registration. `punc_vars[]` maps a subset of variable IDs to punctuation classes. Exported helpers are `spk_get_var_header()`, `spk_get_var()`, and `spk_set_num_var()`. Other key APIs include `speakup_register_var()`, `speakup_unregister_var()`, `spk_var_header_by_name()`, `spk_set_string_var()`, `spk_set_mask_bits()`, `spk_strlwr()`, and `spk_s2uchar()`.

## Control Flow
The first `speakup_register_var()` call initializes `var_ptrs` from `var_headers` and seeds defaults by calling the relevant setter. `spk_set_num_var()` handles default replacement, explicit set, increment, and decrement; validates range; updates shared backing storage; converts time vars to jiffies when needed; adjusts punctuation masks; applies multiplier/offset formatting; and, for synth-specific vars, emits formatted control strings through `synth_printf()` unless the backend intercepted the adjustment. `spk_set_string_var()` restores defaults or copies bounded strings into the active target. `spk_set_mask_bits()` validates punctuation-class mutations against `spk_chartab` semantics before setting or clearing mask bits.

## Dependencies
This file depends on Speakup globals from `spk_priv.h` and `speakup.h`: punctuation tables, chartab contents, synth-global pointers, timing globals, and synth-formatting buffers.

## Integration Points
Procfs/sysfs/config paths elsewhere in Speakup can resolve names through `spk_var_header_by_name()` and apply changes through these setters. Synth backends participate via `synth_adjust`, per-variable `synth_fmt`, and optional symbolic output tables.

## Risks
`spk_var_header_by_name()` assumes `var_ptrs[i]` is initialized, so using it before registration would be unsafe. String copying relies on caller-managed storage and can return `-ERESTART` to signal default restoration, which consumers must interpret correctly. Numeric setters mix internal state mutation with side-effecting synthesizer output, so failed synth transactions can leave software state changed.

## Test/Build Signals
Build signals are the exported GPL symbols and the dependence on valid `MAXVARS`/`enum var_id_t` alignment with `var_headers[]`. Runtime checks should cover range enforcement, punctuation mask updates, synth formatting for rate/pitch-like vars, default restoration, and chartab validation failures.
