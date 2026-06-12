# Research: sources/linux/scripts/kconfig/mnconf-common.h

## Purpose
`mnconf-common.h` declares shared search-jump state and helpers used by menuconfig-style front ends and text-box callbacks.

## Important APIs/Data Structures
- `struct search_data` carries a pointer to the jump-key list and the selected `struct menu *target`.
- `jump_key_char` is the externally visible current jump-key counter.
- Function declarations cover `next_jump_key()`, `handle_search_keys()`, and `get_jump_key_char()`.

## Control Flow
The header is declarative. Callers initialize a `search_data` with a jump-key list, pass `handle_search_keys()` as a callback to a text viewer, and inspect `target` after a matching numeric key.

## Dependencies
It depends on `<stddef.h>` for `size_t` and `list_types.h` for `struct list_head`. It forward-declares `struct menu` through pointer use inside `struct search_data`.

## Integration Points
`mconf.c` includes this header for search UI handling, while `mnconf-common.c` provides the implementation. `menu.c` uses the same jump-key concept when rendering relation strings.

## Risks
The header exposes global mutable state, so concurrent or nested searches would need careful resetting. Consumers must ensure the list referenced by `search_data.head` remains alive for the whole text-box interaction.

## Test/Build Signals
Compilation of `mconf` validates type compatibility. Runtime signals are successful numbered search jumps and correct reset of `jump_key_char` between search result renderings.
