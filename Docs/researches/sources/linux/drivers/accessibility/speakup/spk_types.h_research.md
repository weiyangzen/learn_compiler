# Research: sources/linux/drivers/accessibility/speakup/spk_types.h

## Purpose
- Defines the core enums, shared structs, and abstract transport/synth interfaces that all Speakup modules use to communicate.
- It is the subsystem's fundamental data-model header, covering variables, per-console review state, transport callbacks, synth descriptors, and speech-related bookkeeping.

## Important APIs/Data Structures
- Important enums are `var_type_t`, the update-mode constants `E_DEFAULT`/`E_SET`/`E_INC`/`E_DEC`/`E_NEW_DEFAULT`, and `var_id_t`, whose ordering is explicitly significant for keymap decoding.
- Important data structures include `struct st_spk_t`, `struct st_var_header`, `struct num_var_t`, `struct string_var_t`, `struct var_t`, `struct st_bits_data`, `struct spk_io_ops`, `struct spk_synth`, `struct speakup_info_t`, and `struct bleep`, plus the convenience macros that map `vc` to fields in `speakup_console[]`.

## Control Flow
- The header has no executable control flow, but it defines the contracts that drive almost all runtime behavior: `spk_io_ops` is how transports move bytes, `spk_synth` is how synth modules register capabilities, and `var_t`/`st_var_header` are how sysfs and runtime variable updates are routed.
- Its macros also shape how the core review code reads and writes per-console state, making layout changes here immediately observable across `main.c` and related files.

## Dependencies
- Depends on a broad set of kernel type and device headers because the structures span filesystems, devices, waits, locking, module registration, and VT state.
- The rest of the Speakup directory depends on these definitions being stable and consistent, especially the `spk_synth` callback signatures and the ordering-sensitive `var_id_t` enum.

## Integration Points
- Every file in this work item builds on this header, so it is the most central integration contract in the directory.
- Transport backends implement `spk_io_ops`, synth modules populate `spk_synth`, sysfs logic interprets `var_t`, and the core review engine stores live console state in `st_spk_t`.

## Risks
- Any structural or enum-order change here has extremely wide blast radius, and some invariants are only documented in comments rather than enforced by the compiler.
- Because the header mixes policy-level enums with low-level transport signatures, maintenance mistakes can simultaneously affect key bindings, sysfs, transport probing, and speech-thread behavior.

## Test/Build Signals
- The strongest build signal is whole-directory compilation: if these structures or enums drift, many different files should fail together.
- Runtime confidence is broad but indirect, since virtually all Speakup behavior depends on the definitions in this header being correct.
