# Research: sources/linux/fs/dlm/debug_fs.c

## Purpose

`debug_fs.c` implements the DLM debugfs surface. It exposes lockspace resource state in several textual formats, exposes the per-lockspace waiters list, and adds per-peer communication diagnostics plus a raw message injection endpoint for midcomms debugging.

## Important APIs/data structures

- `dlm_register_debugfs()` and `dlm_unregister_debugfs()` create and remove the global `debugfs` root `dlm/` and its `comms/` subdirectory.
- `dlm_create_debug_file()` and `dlm_delete_debug_file()` add/remove per-lockspace files named `<ls>`, `<ls>_locks`, `<ls>_all`, `<ls>_toss`, and `<ls>_waiters`.
- `dlm_create_debug_comms_file()` and `dlm_delete_debug_comms_file()` add/remove per-node communication files: `state`, `flags`, `send_queue_count`, `version`, and writable `rawmsg`.
- `format1_seq_ops` through `format4_seq_ops` share `table_seq_start()`, `table_seq_next()`, `table_seq_stop()`, and `table_seq_show()` while selecting a different printer.
- `format1_fops` through `format4_fops`, `waiters_fops`, and `dlm_rawmsg_fops` are the file-operation entry points.
- `debug_buf` plus `debug_buf_lock` provide a fixed-size shared buffer for `waiters_read()`.

## Control flow

At module debug initialization, `dlm_register_debugfs()` creates `dlm/` and `dlm/comms/`. When a lockspace is created, `dlm_create_debug_file()` installs resource and waiter files rooted at `dlm/`; when it is released, `dlm_delete_debug_file()` removes the saved dentries from `struct dlm_ls`.

Resource reads enter one of the `table_open*()` functions, set `seq->private` to the `dlm_ls`, and iterate either `ls_slow_active` or `ls_slow_inactive` under `ls_rsbtbl_lock`. For each `dlm_rsb`, `table_seq_show()` dispatches to `print_format1()` through `print_format4()`, which lock the resource with `lock_rsb()` while dumping names, LVB bytes, queue membership, modes, flags, and timing fields.

Writable debug paths are intentionally narrow. `<ls>_locks` accepts an artificial LKB description and calls `dlm_debug_add_lkb()`. `<ls>_waiters` reads the waiters list under `dlm_lock_recovery_try()` and can add a waiter entry with `dlm_debug_add_lkb_to_waiters()`. `rawmsg` validates the size, copies a packet from userspace, and passes it to `dlm_midcomms_rawmsg_send()`.

## Dependencies

This file depends on Linux `debugfs`, `seq_file`, user-copy helpers, and slab allocation. Within DLM it uses `dlm_internal.h` for `struct dlm_ls`, `struct dlm_rsb`, and `struct dlm_lkb`; `lock.h` for resource locking and debug mutation helpers; `midcomms.h` for communication state and raw send hooks; and `ast.h` for queued AST debug integration through lock state.

## Integration points

- `lockspace.c` calls `dlm_create_debug_file()` after successful lockspace join and `dlm_delete_debug_file()` during release.
- The midcomms layer can call `dlm_create_debug_comms_file()` for each peer and later remove it with `dlm_delete_debug_comms_file()`.
- `lock.c` supplies the debug mutation hooks used by the writable lock and waiter files.
- The debugfs functions are compiled out through inline stubs in `dlm_internal.h` when `CONFIG_DLM_DEBUG` is disabled.

## Risks

- The seq iterators hold `ls_rsbtbl_lock` while walking slow lists and each printer also takes `res_lock`; future changes must preserve that lock ordering.
- `waiters_read()` uses a single global 4096-byte buffer, so output is truncated silently once the buffer fills.
- Writable debug files can synthesize LKBs, waiters, or raw messages; these paths are useful for diagnostics but dangerous in production-like systems.
- Resource names are printed as strings in some formats, so non-printable names are only safely handled by formats that explicitly switch to hex.

## Test/build signals

Build coverage requires `CONFIG_DLM_DEBUG` and debugfs support. Runtime signals include successful creation of `dlm/` debugfs entries, readable seq output without lockdep warnings, correct waiters output while the recovery read lock is available, and `rawmsg` returning `-EINVAL`, `-ENOMEM`, or `-EFAULT` on invalid inputs rather than corrupting midcomms state.

