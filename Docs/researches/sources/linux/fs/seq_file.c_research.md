# Research: sources/linux/fs/seq_file.c

## Purpose
This file implements the generic `seq_file` framework used by procfs, debugfs, and other synthetic files that expose sequential records. It handles iterator lifecycle, buffered formatting, reads, seeks, overflow retries, single-record wrappers, private data helpers, path formatting, and common list/hlist iteration helpers.

## Important APIs/Data Structures
- `seq_open`, `seq_read`, `seq_read_iter`, `seq_lseek`, and `seq_release` are the core file-operation helpers.
- `struct seq_operations` supplies `start`, `next`, `stop`, and `show` callbacks.
- `single_open`, `single_open_size`, and `single_release` wrap one-shot show functions.
- Formatting helpers include `seq_printf`, `seq_putc`, `seq_puts`, `seq_write`, `seq_escape_mem`, decimal/hex helpers, `seq_pad`, and `seq_hex_dump`.
- Path helpers include `mangle_path`, `seq_path`, `seq_file_path`, `seq_path_root`, and `seq_dentry`.
- Iterator helpers cover list, RCU list, hlist, RCU hlist, and percpu hlist traversal.
- `seq_file_cache` is initialized by `seq_file_init`.

## Control Flow
`seq_open` allocates a `struct seq_file`, initializes its mutex, stores operation callbacks, links the file, and disables `FMODE_PWRITE`. `seq_read_iter` serializes reads on `m->lock`, resets iteration when reading from offset zero, traverses if the requested position differs from `m->read_pos`, allocates a buffer when needed, copies pending buffered bytes first, then calls `start`, `show`, and `next` until it has data or reaches EOF/error. If a record overflows the buffer, it doubles the buffer and retries from the current iterator position.

Seeking uses `traverse` to replay iterator output until the target byte offset and records `m->from` inside the current buffer. Release frees the buffer and the seq object. Single-open helpers allocate a tiny `seq_operations` table whose iterator emits only `SEQ_START_TOKEN`.

## Dependencies
The file depends on VFS file operations, `iov_iter`, kvmalloc-backed buffers, slab caches, mutexes, dentry/path rendering helpers, string escaping and hex helpers, list and hlist primitives, RCU traversal variants, and uaccess through iter copies.

## Integration Points
Many files in this work item use seq_file indirectly through procfs `proc_create_single`, `single_open`, `seq_read`, `seq_lseek`, and `single_release`, especially `cifs_debug.c` and `signalfd.c` fdinfo output. External kernel subsystems use the exported formatting and iterator helpers to implement stable synthetic file reads.

## Risks
Iterator callbacks must advance positions; `seq_read_iter` rate-limits a warning and increments the index if `.next` fails to move. Output size can grow through repeated overflow retries, bounded by `MAX_RW_COUNT`. Callback errors, skipped records, and seek replay must maintain `start`/`stop` symmetry. Callers that attach private data must use the matching release helper to avoid leaks.

## Test/Build Signals
Build coverage requires `seq_file_init` and exported symbols. Runtime signals include partial reads, pread/lseek replay, buffer overflow resizing, `SEQ_SKIP`, single-open proc files, path escaping, list/hlist iterator helpers, and synthetic files with records larger than a page.
