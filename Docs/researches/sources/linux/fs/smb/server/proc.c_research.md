# Research: sources/linux/fs/smb/server/proc.c

## Purpose
Implements optional procfs observability for ksmbd, including `/proc/fs/ksmbd` setup, server statistics output, per-CPU counter lifecycle, and helper creation of proc entries.

## Important APIs/Data Structures
- `static struct proc_dir_entry *ksmbd_proc_fs`: root proc directory handle.
- `struct ksmbd_counters ksmbd_counters`: global per-CPU counters for sessions, tree connects, bytes, and SMB2 request counts.
- `ksmbd_proc_create`: wraps `proc_create_single_data` under the ksmbd proc root.
- `proc_show_ksmbd_stats`: emits server config, protocol bounds, flags, aggregate counters, and per-SMB2-command request counts.
- `ksmbd_proc_init`, `ksmbd_proc_cleanup`, and `ksmbd_proc_reset`: proc root and counter lifecycle.
- `smb2_process_req`: maps SMB2 command constants to display names for stats.

## Control Flow
Initialization creates `/proc/fs/ksmbd`, creates a `sessions` subdirectory, initializes each per-CPU counter, creates the `server` proc file, and resets counters. Cleanup removes the proc subtree, destroys counters, and clears the root pointer. Reset iterates over all counters and sets them to zero. Reads of the server file aggregate counters and format configuration values through `seq_file`.

## Dependencies
- Linux `module.h`, `proc_fs.h`, `seq_file.h`, and percpu counter APIs.
- `misc.h` for proc declarations.
- `server.h` for server configuration accessors and `server_conf`.
- `stats.h` for counter ids and aggregation helpers.
- `smb_common.h` and `smb2pdu.h` for protocol strings and command constants.

## Integration Points
- `server.c` calls `ksmbd_proc_init`, `ksmbd_proc_reset`, and `ksmbd_proc_cleanup`.
- Session management uses `ksmbd_proc_create` for session-related proc entries.
- SMB2 request dispatch increments counters that this file reports.
- User-space diagnostics can read `/proc/fs/ksmbd/server`.

## Risks
- Partial initialization must unwind counters correctly; the code relies on cleanup after failed init.
- Proc output is user-visible and format changes can affect monitoring tools.
- Counter lifecycle is tied to procfs availability; consumers must handle absent proc entries when setup fails.

## Test/Build Signals
- `CONFIG_PROC_FS` builds compile and link this implementation; non-procfs builds rely on stubs from `misc.h`.
- Runtime smoke tests should verify `/proc/fs/ksmbd/server` exists, reports configured names/protocols, and updates counters after SMB2 traffic.
- Module load/unload tests catch counter cleanup and proc removal issues.
