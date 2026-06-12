# Research: sources/linux/tools/testing/selftests/landlock/audit_test.c

## Purpose

This Landlock selftest verifies audit logging for Landlock domains and denials. It checks domain allocation/deallocation records, signal-scope denial records, log muting flags, fork and thread propagation semantics, TSYNC behavior, and cross-exec logging behavior with helper programs.

## Important APIs/Data Structures

- The `audit` fixture owns an `audit_filter` and audit Netlink FD for tests that use the current executable filter.
- The `audit_flags` fixture adds a shared `domain_id` mapping and runs variants over `restrict_flags`.
- The `audit_exec` fixture installs an executable filter for `bin_wait_pipe_sandbox` and runs variants over exec-related logging flags.
- `matches_log_signal()` matches `AUDIT_LANDLOCK_ACCESS` signal-scope denial records and optionally extracts a domain ID.
- `thread_data`, `thread_audit_test()`, and `thread_sandbox_deny_twice()` coordinate threaded restriction/denial scenarios through pipes.
- `matches_log_fs_read_root()` matches filesystem read-dir denial records for `/`.
- Landlock UAPI calls include `landlock_create_ruleset()`, `landlock_restrict_self()`, `LANDLOCK_SCOPE_SIGNAL`, and logging flags such as `LANDLOCK_RESTRICT_SELF_LOG_SAME_EXEC_OFF`, `LANDLOCK_RESTRICT_SELF_LOG_SUBDOMAINS_OFF`, `LANDLOCK_RESTRICT_SELF_LOG_NEW_EXEC_ON`, and `LANDLOCK_RESTRICT_SELF_TSYNC`.

## Control Flow

The base `audit` fixture disables broad capabilities, temporarily enables `CAP_AUDIT_CONTROL`, initializes audit with an executable filter, and clears the capability. Teardown restores audit filter state and closes the audit socket through `audit_cleanup()`.

The `layers` test creates a signal-scoped ruleset and forks a child that repeatedly stacks Landlock domains up to the layer limit. Each layer triggers a denied `kill(getppid(), 0)`, matches the access record, matches the corresponding allocation record, and records monotonically increasing domain IDs. After the child exits, the parent verifies deallocation records in last-in-first-out order.

The `thread` test checks that domain allocation audit records use the thread-group ID rather than a secondary thread ID. Thread and parent synchronize through pipes so the parent can read denial/allocation records before letting the thread exit and produce a deallocation record.

`log_subdomains_off_fork`, `log_subdomains_off_tsync`, and `tsync_override_log_subdomains_off` verify propagation and overriding of audit log muting across fork and thread synchronization. Each uses an initial baseline or muted phase, drains records, applies `landlock_restrict_self()` with selected logging flags, then proves whether a later denial is logged or suppressed.

The `audit_flags.signal` variant test forks a child that creates a signal-scoped domain with each logging flag combination, triggers denials, validates allocation/deallocation records when logging is enabled, and verifies record suppression when same-exec logging is disabled.

The `audit_exec.signal_and_open` variant test forks and then `execve()`s `wait-pipe-sandbox`. Parent/child pipes stage denied signal and filesystem operations across multiple sandbox layers. The parent verifies that `LOG_NEW_EXEC_ON` enables current-domain signal logging after exec and that `LOG_SUBDOMAINS_OFF` suppresses child-domain filesystem and signal records.

## Dependencies

The file depends on `audit.h` for audit Netlink setup and record matching, `common.h` for capability helpers and helper binary names, Linux Landlock UAPI headers, pthreads, pipes, fork/exec/wait, `prctl(PR_SET_NO_NEW_PRIVS)`, and signal permission checks through `kill()`.

## Integration Points

This test is a direct integration point between Landlock enforcement and Linux audit. It also integrates with the Landlock selftest helper binaries, especially `wait-pipe-sandbox`, to validate behavior after `execve()`. Its fixtures mutate global audit state and therefore must coordinate with audit socket ownership and cleanup carefully.

## Risks

Audit record ordering can be affected by asynchronous credential/domain deallocation, so tests rely on helper logic that skips stale records and temporarily increases timeouts for deallocation. The suite is sensitive to auditd or any other audit listener already running. Regex expectations encode exact audit text fields, process names, executable filters, and domain lifecycle semantics. Threaded and forked tests can fail indirectly if pipe synchronization, capability changes, or cleanup ordering changes.

## Test/Build Signals

Expected pass signals are matched access records, allocation records, deallocation records, and empty record counts in muted phases. Common skip/failure signals include audit initialization failure with `-EEXIST` when another audit listener is active, `-EAGAIN` when no record arrives, nonzero child/thread return status, mismatched domain IDs, and unexpected remaining `audit_count_records()` counts. The file is built as a Landlock `*_test.c` target and links with libcap and pthreads through the local Makefile.
