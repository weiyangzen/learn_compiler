# Research: sources/linux/scripts/kconfig/lxdialog/textbox.c

## Purpose
`textbox.c` implements a scrollable ncurses text viewer used for help, README, and search results in menuconfig. It supports vertical and horizontal scrolling plus optional caller-defined key handling.

## Important APIs/Data Structures
- Public API: `dialog_textbox(const char *title, const char *tbuf, int initial_height, int initial_width, int *_vscroll, int *_hscroll, int (*extra_key_cb)(int, size_t, size_t, void *), void *data)`.
- Static state tracks `buf`, current `page` pointer, start/end offsets, `page_length`, `hscroll`, and begin/end flags.
- `extra_key_cb` receives key plus visible byte range and caller data.

## Control Flow
The dialog initializes page position from optional scroll state, sizes the window, draws a text box, prints the first page, then handles navigation keys. `get_line()` advances through the buffer line by line; `back_lines()` rewinds to previous lines; `print_page()` renders the visible page; `refresh_text_box()` updates visible offsets. On exit it stores vertical and horizontal scroll positions back to caller-provided pointers.

## Dependencies
It depends on `dialog.h`, ncurses, shared drawing helpers, and `MAX_LEN` line truncation.

## Integration Points
`mconf.c` uses it for help and search. `mnconf-common.c` supplies `handle_search_keys()` as an extra key callback so numbered search results can jump back into a target menu.

## Risks
Scroll positions and callback ranges are byte offsets, not character-cell positions. Very long lines are truncated at `MAX_LEN` before horizontal scrolling. `print_position()` divides by `strlen(buf)`, so empty buffers need careful handling by callers. Maintaining page pointer correctness across resize and scroll-state save/restore is delicate.

## Test/Build Signals
Runtime checks should cover help text with many pages, long lines, horizontal scrolling, first/last page movement, resize, saved scroll restoration, empty or very short text, and search-result jump keys.
