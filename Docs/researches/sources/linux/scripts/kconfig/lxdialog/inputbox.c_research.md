# Research: sources/linux/scripts/kconfig/lxdialog/inputbox.c

## Purpose
`inputbox.c` implements a modal ncurses text-input dialog used by menuconfig for string, int, hex, load-file, save-file, and search prompts.

## Important APIs/Data Structures
- Public API: `dialog_inputbox(const char *title, const char *prompt, int height, int width, const char *init)`.
- Global output buffer: `dialog_input_result[MAX_LEN + 1]`.
- Internal cursor state tracks logical position, visible horizontal offset, input-box x coordinate, current length, and selected button.

## Control Flow
The function initializes `dialog_input_result` from `init`, validates terminal size, draws a centered dialog and input field, then renders the initial visible slice. The input loop edits the buffer with printable characters, backspace, left/right movement, and horizontal scrolling. Navigation switches focus among input, OK, and Help buttons. It returns `0` for OK, `1` for Help, `KEY_ESC` for escape, or restarts on resize.

## Dependencies
It depends on `dialog.h`, ncurses drawing/input, `isprint()`, shared button rendering, and shared color attributes.

## Integration Points
`mconf.c` uses it for scalar symbol editing, config load/save filenames, and search terms. Callers read the resulting string from `dialog_input_result` after a successful OK result.

## Risks
All callers share a single global result buffer. Input is byte-oriented and bounded by `MAX_LEN`, so multibyte character cursor behavior is not fully modeled. Redraw logic must keep logical position, input offset, and visible text synchronized.

## Test/Build Signals
Runtime tests should type, insert in the middle, backspace, move left/right past the visible field, hit Help, accept with Enter, cancel with escape, resize, and attempt input at `MAX_LEN`.
