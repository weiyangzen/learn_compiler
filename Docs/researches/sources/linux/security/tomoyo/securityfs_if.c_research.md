# Research: sources/linux/security/tomoyo/securityfs_if.c

## Purpose
Creates and services TOMOYO's `securityfs` control files, including self-domain read/write support and policy/audit/query file operations.

## Important APIs/Data Structures
`tomoyo_interface_init()` creates the `/sys/kernel/security/tomoyo` directory and entries. File operations dispatch to `tomoyo_open_control()`, `tomoyo_read_control()`, `tomoyo_write_control()`, `tomoyo_poll_control()`, and self-domain transition helpers.

## Control Flow
Open maps an inode private key to a TOMOYO control buffer. Reads, writes, poll, and release delegate to control-layer helpers. `self_domain` writes normalize a requested domain, validate it, check `manual_domain_transition` permission, assign the target domain, and update current task domain reference counts.

## Dependencies
Depends on `securityfs`, TOMOYO task/domain structures, ACL checking, domain assignment, line normalization, and user-copy helpers such as `memdup_user_nul()` and `copy_to_user()`.

## Integration Points
Initialized via the TOMOYO LSM `initcall_fs` hook in `tomoyo.c`. It is the userspace-facing policy management surface for domain policy, exception policy, audit, query, profile, manager, version, and stat files.

## Risks
Manual domain transitions directly mutate current task TOMOYO state and must keep reference counts balanced. Interface creation is skipped unless TOMOYO is enabled and the current domain is the kernel domain, so boot ordering affects visibility.

## Test/Build Signals
Build signal is successful TOMOYO securityfs compilation. Runtime validation is mounting securityfs, reading `self_domain`, exercising policy/control file open/read/write/poll paths, and verifying denied/allowed manual transitions.
