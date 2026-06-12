# Research: sources/linux/security/landlock/task.c

## Purpose
This file registers Landlock LSM hooks for task-oriented isolation: ptrace restrictions, abstract Unix socket scoping, signal scoping, and SIGIO/SIGURG owner signaling. It enforces Landlock domain hierarchy rules outside filesystem and network-port access checks.

## Important APIs/Data Structures
- `domain_scope_le()` tests whether one domain hierarchy is an ancestor of another.
- `domain_ptrace()` grants ptrace only when the tracer domain is less restrictive than or equal to the tracee domain.
- `domain_is_scoped()` evaluates per-layer scope masks for IPC-like relationships.
- `unix_scope` and `signal_scope` are `access_masks` selectors used with `landlock_get_applicable_subject()`.
- `landlock_hooks[]` binds hook functions to LSM hook names.

## Control Flow
Ptrace hooks compare parent and child domains and log denials when the hierarchy relationship is invalid. Unix socket hooks first find an applicable subject, then ignore non-abstract sockets and already-permitted datagram peers before applying scope checks. `hook_task_kill()` handles same-thread-group exceptions when no explicit credentials are provided, then compares sender and target domains. `hook_file_send_sigiotask()` uses the fowner subject saved on the file and applies signal scoping to asynchronous file notifications.

## Dependencies
The file depends on Landlock audit, credential, domain, filesystem, ruleset, setup, and task headers, plus core LSM hook and task/signal primitives. Unix socket support comes through `net/af_unix.h` and socket structures.

## Integration Points
`landlock_add_task_hooks()` is called during Landlock initialization to register the LSM hooks under `landlock_lsmid`. Denial logging uses Landlock request types and common LSM audit data.

## Risks
Hierarchy comparisons must handle `NULL` domains correctly for unrestricted tasks. Socket scope checks require correct Unix socket locking assumptions. Signal exceptions must remain aligned with thread credential changes and POSIX threading behavior.

## Test/Build Signals
Exercise ptrace between unrelated, parent, and child domains; abstract versus pathname Unix sockets; datagram peer reuse; cross-domain signals; same-thread-group signal exceptions; and file-owner SIGIO paths. Build signals include LSM hook registration and `CONFIG_AUDIT`-dependent logging fields.
