# Research: sources/linux/security/tomoyo/audit.c

## Purpose

`audit.c` implements TOMOYO's audit-log formatting, admission, in-memory queueing, reading, and polling. It builds detailed log strings from request information, execution context, object metadata, and policy profile settings, then exposes queued logs to the TOMOYO securityfs audit interface.

## Important APIs and Data Structures

- `tomoyo_print_bprm()` formats `struct linux_binprm` argument and environment data for exec audit records, using `struct tomoyo_page_dump` to read pages.
- `tomoyo_filetype()` maps inode mode bits to TOMOYO condition keyword strings.
- `tomoyo_print_header()` builds the audit header with timestamp, profile, mode, grant/reject status, pid/uid/gid credentials, and optional path metadata from `struct tomoyo_obj_info`.
- `tomoyo_init_log()` assembles a full log buffer, including header, exec details, symlink target, domain name, and caller-supplied message.
- `struct tomoyo_log` stores a queued log list node, string pointer, and accounted allocation size.
- `tomoyo_log`, `tomoyo_log_lock`, `tomoyo_log_wait`, and `tomoyo_log_count` maintain the global in-memory audit queue.
- `tomoyo_get_audit()` decides whether a granted or rejected request should be logged based on policy-loaded state, profile preferences, matched ACL grant-log override, and config bits.
- Public functions `tomoyo_write_log2()`, `tomoyo_write_log()`, `tomoyo_read_log()`, and `tomoyo_poll_log()` provide logging, reading, and poll readiness.

## Control Flow

Callers create audit records through `tomoyo_write_log()` or `tomoyo_write_log2()`. `tomoyo_write_log()` first computes formatted payload length with `vsnprintf(NULL, 0, ...)`, then delegates to `tomoyo_write_log2()`. `tomoyo_write_log2()` calls `tomoyo_get_audit()` to determine whether the event should be recorded. If logging is enabled, it builds a string with `tomoyo_init_log()`, allocates a `tomoyo_log` entry, accounts memory usage, appends the entry to the global queue under `tomoyo_log_lock`, and wakes readers.

`tomoyo_init_log()` first calls `tomoyo_print_header()`. For exec events with `r->ee`, it resolves the executable path and formats argv/envp data. For symlink-related object info it appends the symlink target. It then writes the header, optional exec or symlink block, domain name, and caller-specific audit message into one rounded allocation.

Readers call `tomoyo_read_log()` through the securityfs interface. It avoids refilling when the per-reader buffer already has pending content, frees any previous read buffer, pops the oldest queued entry under the spinlock, updates memory usage and count, then hands the log string to the caller's `tomoyo_io_buffer`. `tomoyo_poll_log()` reports readable state when queued logs exist and otherwise waits on `tomoyo_log_wait`.

## Dependencies

- TOMOYO core types and helpers from `common.h`, including request info, domains, profiles, ACLs, modes, condition keywords, object attributes, time conversion, page dumping, realpath resolution, memory quota arrays, and policy-loaded state.
- Kernel allocation APIs with `GFP_NOFS`, list handling, spinlocks, wait queues, poll flags, credentials, pids, uid/gid conversion, mode macros, and block/char device macros.
- The securityfs TOMOYO audit reader uses `tomoyo_read_log()` and `tomoyo_poll_log()` from elsewhere in the TOMOYO interface code.

## Integration Points

- Called by TOMOYO access-check paths to record grant or reject decisions.
- Reads profile configuration through `tomoyo_profile()` and `p->config`/`p->pref`, so administrative policy directly controls audit volume.
- Uses TOMOYO memory accounting via `tomoyo_memory_quota[TOMOYO_MEMORY_AUDIT]` and `tomoyo_memory_used[TOMOYO_MEMORY_AUDIT]`.
- Integrates with exec checking through `r->ee->bprm` and with object checks through `r->obj`.
- Exposes queued logs to `/sys/kernel/security/tomoyo/audit`, as described by the TOMOYO Kconfig help.

## Risks

- Audit formatting allocates memory while access checks are in progress; allocation failures silently drop the log.
- `tomoyo_print_bprm()` truncates long argv/envp output and must avoid overrun while escaping bytes and scanning pages.
- Header construction uses a fixed 4096-byte buffer and drops the log if object metadata overflows it.
- Queue admission depends on both entry count preference and memory quota; logs can be dropped when either limit is hit.
- `tomoyo_get_audit()` returns false before policy is loaded, so early decisions are not audited through this queue.
- Spinlock-protected global queue state must stay consistent with memory accounting and wakeups.

## Test and Build Signals

- Build signals include successful compilation against current `struct tomoyo_request_info`, `struct tomoyo_obj_info`, profile config arrays, and poll APIs.
- Unit-style tests should exercise header creation with and without object attributes, exec logs with long argv/envp, symlink target logging, and file type formatting for all mode classes.
- Runtime tests should verify grant/reject profile settings, matched ACL grant-log overrides, audit-count limit behavior, audit memory quota rejection, FIFO read order, and poll readiness.
- Securityfs integration should confirm logs are readable from `/sys/kernel/security/tomoyo/audit` and that reading removes entries and reduces TOMOYO audit memory accounting.
