# Research: sources/linux/drivers/input/vivaldi-fmap.c

## Purpose
This file provides a small exported helper for ChromeOS Vivaldi keyboard function-row mapping. It formats a function-row physical key map for sysfs display.

## Important APIs/Data Structures
- `vivaldi_function_row_physmap_show()` accepts `struct vivaldi_data` and a sysfs buffer, then emits space-separated two-digit hex entries followed by a newline.
- The function uses `data->num_function_row_keys` and `data->function_row_physmap`.
- `EXPORT_SYMBOL_GPL()` makes the helper available to other GPL kernel code.

## Control Flow
If there are no function-row keys, the helper returns zero. Otherwise it iterates over the physical map, appends each key with `sysfs_emit_at()`, adds a newline, and returns the byte count.

## Dependencies
The file depends on `linux/input/vivaldi-fmap.h`, sysfs formatting helpers from the kernel, and module/export infrastructure.

## Integration Points
Keyboard drivers that own a `struct vivaldi_data` can call this helper from a sysfs attribute show method to expose the function-row physical mapping consistently.

## Risks
The helper trusts that `function_row_physmap` is valid for `num_function_row_keys` entries. Formatting is fixed to two uppercase hex digits, so larger key values will still print but may exceed two characters naturally through `%02X`.

## Test/Build Signals
Build users of `vivaldi_function_row_physmap_show()` and verify the exported symbol resolves. Runtime checks are sysfs reads showing no output for zero keys and a single-line space-separated hex list for populated maps.
