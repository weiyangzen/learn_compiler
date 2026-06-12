# Research: sources/linux/drivers/accessibility/speakup/selection.c

## Purpose
- Provides asynchronous wrappers around console cut-and-paste operations so Speakup review commands can mark, cut, and paste text without doing selection work directly inside speech-control paths.
- It also centralizes tty reference management for those operations.

## Important APIs/Data Structures
- The public entry points are `speakup_set_selection()`, `speakup_cancel_selection()`, `speakup_paste_selection()`, and `speakup_cancel_paste()`.
- The core data structure is `struct speakup_selection_work`, which bundles a `work_struct`, a copied `struct tiocl_selection`, and a referenced `tty_struct *` for the deferred worker.

## Control Flow
- Callers acquire a tty reference, claim the work item with `cmpxchg()`, populate selection coordinates from the global Speakup markers, and schedule work on an unbound worker.
- The workers recheck the foreground console, clear existing selections when cutting, invoke `set_selection_kernel()` or `paste_selection()`, and finally drop the tty reference; cancellation uses `cancel_work_sync()` plus `xchg()` to clean up queued but unrun work.

## Dependencies
- Depends on console selection internals, workqueues, tty reference counting, and the global selection coordinates and `spk_sel_cons` state maintained by `main.c`.
- It also relies on `console_lock()` around `clear_selection()` because the selection helpers touch shared console state outside Speakup's own spinlock domain.

## Integration Points
- The file is invoked by the review commands `speakup_cut()` and `speakup_paste()` in `main.c`, giving those command handlers a safe way to interact with the kernel's selection layer.
- It keeps selection side effects separate from the speech-buffering logic, which reduces the amount of slow console work done while processing keyboard events.

## Risks
- Only one outstanding selection and one outstanding paste request are supported, so callers can legitimately receive `-EBUSY` if a previous operation is still queued.
- There is also a correctness check that the marked console still matches the foreground console when the worker runs; if that changes, Speakup logs a warning and abandons the selection rather than cutting on the wrong console.

## Test/Build Signals
- Runtime success is visible when mark/cut and paste review commands work without `-EBUSY` or `Selection: mark console not the same as cut` warnings.
- Build confidence comes from these helpers compiling against the current console-selection and tty APIs, since they touch kernel-internal interfaces rather than a stable user-facing layer.
