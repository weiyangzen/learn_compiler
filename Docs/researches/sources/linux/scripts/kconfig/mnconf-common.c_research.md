# Research: sources/linux/scripts/kconfig/mnconf-common.c

## Purpose
`mnconf-common.c` provides shared search-result jump-key behavior for menuconfig-style front ends. It maps numbered keys `1` through `9` to visible search result locations and exposes the current jump-key character to menu help rendering.

## Important APIs/Data Structures
- Global `jump_key_char` stores the last assigned jump key.
- `next_jump_key(int key)` cycles outside-range input to `1` and wraps `9` back to `1`.
- `handle_search_keys(int key, size_t start, size_t end, void *_data)` handles numeric keypresses within a visible text range.
- `get_jump_key_char()` advances and returns the next jump key for annotation.
- `struct search_data` comes from `mnconf-common.h` and carries a `list_head` of `jump_key` entries plus a target menu.

## Control Flow
`get_relations_str()` in `menu.c` calls `get_jump_key_char()` while building search result text, and records each jump target's text offset in a list. During `dialog_textbox()`, `handle_search_keys()` receives keypresses and visible byte range, walks jump entries in the same numbering sequence, ignores entries before the visible range, stops beyond the range, and sets `data->target` when the pressed number matches.

## Dependencies
It depends on Linux-style `list.h`, `expr.h` for `struct jump_key`, and `mnconf-common.h` for `struct search_data`.

## Integration Points
`mconf.c` initializes `jump_key_char`, passes `handle_search_keys()` into `dialog_textbox()`, and re-enters `conf()` with the selected target when the callback succeeds. `menu.c` has a weak `get_jump_key_char()` fallback that this file overrides when linked.

## Risks
The numbering sequence must match between render time and key-handling time. Offsets are byte offsets in the generated string, so any post-render text modification would break mapping. Only nine keys are available per visible range.

## Test/Build Signals
Runtime checks should search for enough symbols to produce more than nine locations, scroll search results, press visible numeric keys, and verify that jumps enter the intended menu. Linking should confirm this strong `get_jump_key_char()` overrides the weak menu fallback.
