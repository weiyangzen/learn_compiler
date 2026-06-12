# Research: sources/linux/drivers/tty/vt/vc_screen.c

## Purpose

`vc_screen.c` implements `/dev/vcs*`, `/dev/vcsa*`, and `/dev/vcsu*` character devices that expose virtual console screen memory to userspace. It supports reading glyph bytes, reading attribute/glyph pairs with a small header, reading Unicode screen data, writing non-Unicode screen data, polling for VT updates, async notification, and sysfs device creation.

The device family replaces older screendump-style access and provides permission-controllable screen inspection.

## Important APIs and Data Structures

- Minor layout macros:
  - `console(inode)`: low 6 bits select foreground proxy or tty index.
  - `use_unicode(inode)`: bit 6 selects Unicode mode.
  - `use_attributes(inode)`: bit 7 selects attribute mode.
- `HEADER_SIZE`: four-byte vcsa header containing rows, columns, cursor x, cursor y.
- `CON_BUF_SIZE`: page-sized or small-config transfer buffer.
- `struct vcs_poll_data`: per-file notifier state with `notifier`, console number, event, wait queue, and fasync list.
- File operations:
  - `vcs_lseek()`
  - `vcs_read()`
  - `vcs_write()`
  - `vcs_poll()`
  - `vcs_fasync()`
  - `vcs_open()`
  - `vcs_release()`
- Sysfs/device functions: `vcs_make_sysfs()`, `vcs_remove_sysfs()`, `vcs_init()`.

## Control Flow

`vcs_init()` registers major `VCS_MAJOR`, creates the `vc` class, creates foreground proxy devices `vcs`, `vcsu`, and `vcsa`, and creates numbered devices for initially allocated consoles.

`vcs_open()` rejects unsupported Unicode-with-attributes mode and verifies the selected numbered console is allocated. Console zero is a proxy for the current foreground console.

`vcs_read()` allocates a temporary page buffer, takes `console_lock`, validates offset/alignment, and loops in chunks. Each chunk reselects the VC and revalidates size because user copies can sleep after the lock is dropped. Unicode reads call `vcs_read_buf_uni()`, attribute reads call `vcs_read_buf()`, and plain glyph reads call `vcs_read_buf_noattr()`. The console lock is dropped only while copying the prepared buffer to userspace.

`vcs_write()` does not support Unicode mode. It validates size under `console_lock`, copies each user chunk into a temporary page while unlocked, rechecks the VC and size, writes either glyph-only or attribute/glyph data into screen memory, updates the affected region, and posts a screen update notification.

Polling and fasync allocate `vcs_poll_data` lazily through `vcs_poll_data_get()`. That helper registers a VT notifier and uses `file->f_lock` to resolve races where multiple threads allocate poll data on the same file descriptor. `vcs_notifier()` translates `VT_UPDATE` into `POLLPRI`/`SIGIO` and `VT_DEALLOCATE` into hangup/error notification for matching consoles.

## Dependencies

- VT core exports from `vt.c`: `vc_cons`, `fg_console`, `vc_cons_allocated()`, `vc_uniscr_check()`, `vc_uniscr_copy_line()`, `screen_pos()`, `getconsxy()`, `putconsxy()`, `update_region()`, `vcs_scr_readw()`, `vcs_scr_writew()`, `vcs_scr_updated()`, and VT notifier registration.
- Selection header is included for shared VT interfaces, though selection logic is not central here.
- Kernel character-device, class/device, poll, fasync, notifier, uaccess, and unaligned access APIs.
- Console locking protects screen memory and VC state.

## Integration Points

- `vt.c` calls `vcs_make_sysfs()` when allocating a console and `vcs_remove_sysfs()` when removing one.
- `vt.c` emits `VT_UPDATE` and `VT_DEALLOCATE` notifier events observed by open `/dev/vcs*` files.
- Unicode reads rely on `vc_uni_lines`; if not already present, `vc_uniscr_check()` can lazily initialize it from screen glyph reverse translation.
- Screen writes notify the display driver through `update_region()` and then notify pollers through `vcs_scr_updated()`.

## Risks

- Offset handling differs by mode: Unicode mode requires 32-bit alignment, vcsa mode has a byte header and odd/even handling, and glyph mode is one byte per cell.
- Console state can change while copying to or from userspace; the code mitigates this by rechecking after reacquiring `console_lock`, but partial reads/writes remain possible.
- Unicode-with-attributes minors are reserved but unsupported and must continue returning `-EOPNOTSUPP`.
- `vcs_read_buf()` and `vcs_write_buf()` handle unaligned byte positions in native-endian attribute/glyph pairs; mistakes here produce off-by-one corruption.
- Poll data lifetime depends on unregistering the notifier in `vcs_release()` and correctly resolving lazy-allocation races.
- Foreground proxy devices may change target console between operations, which is intentional but can surprise userspace.

## Test and Build Signals

- Build signal: `vc_screen.o` compiles and links with VT exports.
- Device signals: `/dev/vcs`, `/dev/vcsN`, `/dev/vcsaN`, and `/dev/vcsuN` are created with expected minors.
- Read tests should cover foreground proxy, numbered consoles, plain glyph mode, attribute mode with header, Unicode mode, EOF behavior, seeks, and alignment errors.
- Write tests should cover glyph-only writes, attribute/glyph writes, cursor header writes for non-viewed consoles, partial user-copy failures, and unsupported Unicode writes.
- Poll/fasync tests should observe `POLLPRI` on updates and hangup/error on console deallocation.
