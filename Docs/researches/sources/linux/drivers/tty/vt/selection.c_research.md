# Research: sources/linux/drivers/tty/vt/selection.c

## Purpose

`selection.c` implements virtual-console text selection and paste support for the Linux console. It tracks a single global console selection, manages visual highlighting, stores selected screen text in a kernel buffer, supports word/line/character selection modes, and pastes the stored text through the tty line discipline.

The file is used by `TIOCLINUX` selection ioctls and is partly superseded by `/dev/vcs*` access, as the file header notes.

## Important APIs and Data Structures

- `vc_sel`: global `struct vc_selection` containing:
  - `lock`: mutex protecting the selection buffer and state.
  - `cons`: selected console.
  - `buffer` and `buf_len`: paste buffer contents.
  - `start` and `end`: selected screen byte offsets, with `start == -1` meaning no selection.
- `inwordLut`: 128-bit configurable table for ASCII word-character classification.
- Exported functions:
  - `set_selection_user()`: user-copy and permission wrapper.
  - `set_selection_kernel()`: kernel entry for applying a `struct tiocl_selection`.
  - `clear_selection()`: remove current visual selection.
  - `paste_selection()`: feed current selection contents to a tty.
  - `sel_loadlut()`: update the word-character lookup table.
  - `vc_is_sel()`: report whether a VC owns the current selection.
- Helpers include `highlight()`, `highlight_pointer()`, `sel_pos()`, `store_utf8()`, `vc_selection_store_chars()`, and `vc_do_selection()`.

## Control Flow

`set_selection_user()` copies `struct tiocl_selection` from userspace. Modes that modify selection require `CAP_SYS_ADMIN`; clear and pointer modes are allowed without that capability. It then calls `set_selection_kernel()`.

`set_selection_kernel()` takes `vc_sel.lock` and `console_lock`, then operates on the foreground console through `vc_selection()`. The selection code pokes blanking state, handles clear requests, normalizes historical one-based coordinates with zero meaning max via `umin(v - 1, max)`, forwards mouse reports when console mouse reporting is active, converts coordinate pairs to screen byte offsets, and switches the global selection owner if needed.

`vc_do_selection()` expands the requested range according to character, word, line, or pointer mode. Word selection uses `inword()` and `is_space_on_vt()`; line selection rounds to row boundaries. The visual highlight is updated incrementally when possible, or cleared and rebuilt when the shape changes. Finally `vc_selection_store_chars()` copies selected characters into `vc_sel.buffer`.

`vc_selection_store_chars()` allocates a new buffer before freeing the old one. In Unicode keyboard mode it stores UTF-8 using `screen_glyph_unicode()` and `store_utf8()`; otherwise it stores inverse-translated glyph bytes. It strips trailing spaces on each line and inserts carriage returns when needed.

`paste_selection()` obtains the tty line discipline, takes exclusive tty buffer access, and loops while not throttled to deliver optional bracketed-paste start marker, the selection buffer, and optional end marker. It sleeps when throttled and aborts on signal.

## Dependencies

- VT core exports from `vt.c`: `invert_screen()`, `complement_pos()`, `screen_glyph()`, `screen_glyph_unicode()`, `mouse_report()`, `mouse_reporting()`, and blanking helpers.
- Keyboard mode query from `keyboard.c`: `vt_do_kdgkbmode()` determines whether the selected data should be stored as UTF-8.
- TTY layer: `tty_ldisc_ref_wait()`, `tty_ldisc_receive_buf()`, tty throttling, wait queues, and exclusive buffer locking.
- User memory and capability APIs for ioctl-facing calls.
- Console locking protects screen memory, highlight operations, and the word lookup table.

## Integration Points

- `vt.c` routes `TIOCL_SETSEL`, `TIOCL_PASTESEL`, and `TIOCL_SELLOADLUT` through this file from `tioclinux()`.
- Cursor and screen-update paths in `vt.c` call `clear_selection()` when drawing changes would invalidate the highlight.
- `/dev/vcs*` can be used by userspace instead of this older selection API, but selection still provides paste and highlighting semantics.
- Bracketed paste state is stored in `struct vc_data` by `vt.c` escape-sequence handling and consumed here during paste.

## Risks

- The file explicitly notes locking concerns. `clear_selection()`, `highlight()`, and `highlight_pointer()` may be called from interrupt-related scrollback/front paths and assume the caller holds appropriate console protection.
- Selection state is global, so switching consoles requires careful clearing/reassignment to avoid applying highlights to stale screen memory.
- `vc_sel.cons` is documented as "must not be deallocated"; callers must preserve that lifetime.
- Unicode selection depends on `vc_uni_lines` availability and reverse translation fallbacks, so selected text may differ from original input when the Unicode shadow buffer is unavailable.
- Paste uses tty line discipline receive paths in a way the comment calls unsafe; throttling and signals are handled, but this remains a delicate path.
- The allocation size for Unicode selection is up to four bytes per cell, so very large consoles can allocate noticeably more memory.

## Test and Build Signals

- Build signal: `selection.o` compiles with VT, TTY, and consolemap headers.
- Functional signals include `TIOCLINUX` selection ioctls, selection clear, pointer highlighting, character/word/line range behavior, custom word LUT loading, and paste into N_TTY.
- Unicode-mode selection should be tested with combining characters, wide characters, and fallback glyphs.
- Bracketed paste should emit `ESC [ 200 ~` and `ESC [ 201 ~` only when the foreground VC has bracketed paste enabled.
- Screen redraw, scrollback, font changes, and console resize should clear or update selection without stale highlights.
