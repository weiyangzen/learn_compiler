# Research: sources/linux/include/linux/string_choices.h

## Purpose
Provides tiny boolean-to-literal helpers for common status words so call sites can print consistent strings without hardcoding variants.

## Important APIs/data structures
Helpers include `str_enable_disable()`, `str_enabled_disabled()`, `str_on_off()`, `str_yes_no()`, `str_true_false()`, `str_read_write()`, `str_up_down()`, and inverse macros such as `str_off_on()`. `str_plural()` returns a simple English plural suffix.

## Control flow
Each inline function returns one of two string literals from a boolean, while inverse macros negate the input and reuse the canonical helper.

## Dependencies
Depends only on `linux/types.h` for `bool` and `size_t`.

## Integration points
Used by drivers and subsystems in logs, sysfs text, trace messages, and other places that need stable literal choices.

## Risks
The helpers encode English-only, two-state wording; call sites with tri-state, localized, or protocol-mandated strings should not use them.

## Test/build signals
Compile-only coverage is sufficient. Useful review signal is replacement of ad hoc status strings without changing user-visible ABI text unexpectedly.
