# Research: sources/linux/lib/test_static_key_base.c

## Purpose

`test_static_key_base.c` provides exported static-key symbols used by `test_static_keys.c` to validate static branch behavior across module boundaries. It defines both legacy `struct static_key` objects and newer typed static-key objects, then inverts selected keys at load time to create externally visible true/false combinations.

## Important APIs and Data Structures

- Legacy keys use `struct static_key` with `STATIC_KEY_INIT_TRUE` and `STATIC_KEY_INIT_FALSE`.
- New-style keys use `DEFINE_STATIC_KEY_TRUE()` and `DEFINE_STATIC_KEY_FALSE()`.
- `EXPORT_SYMBOL_GPL()` exposes all keys for another GPL module.
- `invert_key()` toggles a key with `static_key_enabled()`, `static_key_disable()`, and `static_key_enable()`.

## Control Flow

Global key definitions establish initial true and false states. `test_static_key_base_init()` toggles the `base_inv_*` keys so that symbols whose names include `inv` expose the opposite effective state from their initializer. The non-inverted keys remain in their declared state. Exit is empty because key lifetime is tied to module lifetime.

## Dependencies

The module depends on `<linux/module.h>` and `<linux/jump_label.h>`. It requires jump label/static key support and exports symbols that downstream tests resolve at load time.

## Integration Points

`test_static_keys.c` declares these symbols as `extern` and verifies both old and new static-key APIs against them. This base module therefore must be loaded or otherwise built in before the dependent test module can resolve the exported symbols.

## Risks

The module mutates static-key state during init and leaves it changed until unload. If another test assumes the initializer state instead of the post-init state, results will be wrong. Symbol names encode expected behavior, so renaming or changing inversion order can silently break `test_static_keys.c`.

## Test and Build Signals

Build success verifies both legacy and typed static-key declarations. Runtime success is mostly indirect: the module loads successfully and exports symbols; the stronger validation comes from `test_static_keys.c` loading afterward and passing its verification matrix.
