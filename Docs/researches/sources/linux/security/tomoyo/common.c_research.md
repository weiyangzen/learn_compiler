# Research: sources/linux/security/tomoyo/common.c

## Purpose
`common.c` is TOMOYO's policy control and reporting hub. It implements most `/sys/kernel/security/tomoyo/` read/write handlers, profile parsing, namespace output, manager authorization, learning-mode policy generation, enforcing-mode query handling, policy statistics, and built-in policy loading. Enforcement-specific files call into this file for profile modes, audit/supervisor decisions, policy serialization, and update statistics.

## Important APIs and Data Structures
- Exported tables: `tomoyo_mode`, `tomoyo_mac_keywords`, `tomoyo_condition_keyword`, `tomoyo_path_keyword`, `tomoyo_socket_keyword`, and `tomoyo_dif` define stable textual policy syntax shared by parsers, loggers, and report printers.
- `tomoyo_init_policy_namespace()` initializes per-namespace `acl_group`, `group_list`, and `policy_list` heads, sets profile version `20150505`, and links the namespace into `tomoyo_namespace_list`.
- Profile APIs include `tomoyo_assign_profile()`, `tomoyo_profile()`, `tomoyo_write_profile()`, `tomoyo_read_profile()`, `tomoyo_set_mode()`, and preference parsing for audit and learning limits.
- Securityfs lifecycle APIs include `tomoyo_open_control()`, `tomoyo_read_control()`, `tomoyo_write_control()`, `tomoyo_poll_control()`, and `tomoyo_close_control()`, all mediated by `struct tomoyo_io_buffer`.
- Domain and exception policy dispatchers include `tomoyo_write_domain()`, `tomoyo_write_domain2()`, `tomoyo_read_domain()`, `tomoyo_write_exception()`, and `tomoyo_read_exception()`.
- Supervisor/query state is represented by `struct tomoyo_query`, `tomoyo_query_list`, `tomoyo_query_wait`, `tomoyo_answer_wait`, and `tomoyo_query_observers`.
- Statistics and quotas use `tomoyo_stat_updated`, `tomoyo_stat_modified`, `tomoyo_memory_quota`, and `tomoyo_memory_used`.

## Control Flow
- Opening a TOMOYO securityfs node calls `tomoyo_open_control()`, which allocates `struct tomoyo_io_buffer`, assigns type-specific read/write/poll callbacks, allocates buffers based on file mode, increments query observer counts when needed, and registers the buffer with GC.
- Reads call `tomoyo_read_control()`: it locks `io_sem`, sets the userspace output cursor, takes the SRCU policy read lock, flushes queued strings, invokes the type-specific reader, and iterates namespaces for exception/profile reads.
- Writes call `tomoyo_write_control()`: it accumulates complete newline-terminated lines, normalizes them, handles `reset`, `select`, and transition-only commands, verifies the writer via `tomoyo_manager()`, then routes the line through `tomoyo_parse_policy()`.
- `tomoyo_parse_policy()` strips `delete `, resolves namespace prefixes for exception/profile policy, and invokes the selected writer. Domain policy lines are further dispatched by `tomoyo_write_domain2()` to file, network, misc, or task writers.
- `tomoyo_supervisor()` is the central access-decision tail. It writes audit logs, returns immediately for granted requests, updates violation counters, learns policy entries in learning mode, or queues an enforcing-mode query for userspace and waits up to ten seconds for an answer.
- `tomoyo_load_builtin_policy()` feeds compiled-in profile, exception, domain, manager, and stat policy strings through the same parser/write path used by securityfs.

## Dependencies
- Depends on `common.h` for all TOMOYO constants, structures, prototypes, inline refcount helpers, and SRCU helpers.
- Calls enforcement/parsing writers from other TOMOYO files: `tomoyo_write_file()`, `tomoyo_write_misc()`, `tomoyo_write_inet_network()`, `tomoyo_write_unix_network()`, `tomoyo_write_group()`, `tomoyo_write_transition_control()`, and `tomoyo_write_aggregator()`.
- Uses audit/log support declared in `common.h` (`tomoyo_write_log2()`, `tomoyo_init_log()`, `tomoyo_read_log()`, `tomoyo_poll_log()`), string/path helpers (`tomoyo_get_name()`, `tomoyo_get_exe()`, `tomoyo_normalize_line()`), and domain helpers (`tomoyo_assign_domain()`, `tomoyo_find_domain()`, `tomoyo_domain()`).
- Relies on kernel APIs for userspace copying, polling, wait queues, credentials, task lookup, time, and memory allocation.

## Integration Points
- Securityfs glue outside this file should call `tomoyo_open_control()`, `tomoyo_read_control()`, `tomoyo_write_control()`, `tomoyo_poll_control()`, and `tomoyo_close_control()` for TOMOYO interface files.
- Enforcement checks in `file.c`, `mount.c`, `environ.c`, and related TOMOYO modules call `tomoyo_supervisor()` after `tomoyo_check_acl()` to log, learn, ask userspace, or deny.
- `domain.c` calls profile and policy-stat functionality during exec domain transitions and automatic domain creation.
- `gc.c` tracks open `tomoyo_io_buffer` objects registered by this file so removed policy entries are not freed while a read/write cursor still references them.
- Built-in and userspace policy loaders converge on the same parser path, so syntax changes here affect boot-time policy, securityfs writes, and learned policy entries.

## Risks
- `struct tomoyo_io_buffer` holds cursors into RCU-protected policy lists and queued string pointers; GC must continue honoring these cursors or readers can observe freed entries.
- Manager authorization depends on both current domain and executable path. Regressions can either lock out policy management or allow unauthorized policy writes.
- `tomoyo_supervisor()` has mode-dependent semantics: enforcing can deny or retry, learning may auto-add policy, permissive returns success after logging. Small changes can silently alter security behavior.
- Namespace handling in `tomoyo_parse_policy()` and read iteration is shared by exception and profile files; bad cursor reset logic can mix namespaces or skip output.
- Learning-mode patternization rewrites proc, pipe, and socket paths. Over-broad patterns would weaken learned policy, while under-broad patterns can create policy churn.

## Test and Build Signals
- Kernel build signals: this file requires TOMOYO Kconfig options, `builtin-policy.h` unless `CONFIG_SECURITY_TOMOYO_INSECURE_BUILTIN_SETTING` is enabled, and securityfs/audit support symbols declared elsewhere in the TOMOYO directory.
- Functional smoke signals: open/read/write `domain_policy`, `exception_policy`, `profile`, `manager`, `stat`, `.process_status`, `query`, `audit`, and `version` through TOMOYO securityfs nodes.
- Policy parser tests should cover add/delete, namespace-prefixed exception/profile lines, `select domain=`, `select pid=`, `select transition_only`, profile mode parsing, manager denial, and `reset`.
- Enforcement-mode tests should verify query formatting (`Q<serial>-<retry>`), answers (`A<serial>=<answer>`), timeout behavior, retry behavior, and memory quota accounting for query messages.
