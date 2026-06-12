# Research: sources/linux/security/tomoyo/tomoyo.c

## Purpose
Registers TOMOYO as an LSM and maps Linux security hooks to TOMOYO domain, file, path, mount, socket, and task lifecycle checks.

## Important APIs/Data Structures
`tomoyo_domain()` exposes current task domain state. The file mainly defines LSM hook callbacks, `tomoyo_blob_sizes`, `tomoyo_enabled`, `tomoyo_hooks`, and `DEFINE_LSM(tomoyo)`.

## Control Flow
Initialization registers hooks, assigns the kernel domain to the boot task, and initializes TOMOYO memory management. Exec hooks perform policy loading and domain transition/read checks. Path and file hooks translate kernel operations into TOMOYO permission types. Task hooks copy/free per-task domain state, and socket hooks delegate to `network.c`.

## Dependencies
Depends on Linux LSM infrastructure, task security blobs, bprm/file/path/socket hooks, TOMOYO policy engines for path/open/mount/network checks, and optional userspace policy loader configuration.

## Integration Points
This is the central integration point tying TOMOYO helpers to the kernel security framework. It invokes `tomoyo_interface_init()` for securityfs and delegates network checks to `tomoyo_socket_*_permission()`.

## Risks
Exec transition state uses `old_domain_info` across credential changes and must be restored or released on all paths. Hook translations must preserve VFS semantics such as `RENAME_EXCHANGE`, `__FMODE_EXEC`, chown uid/gid validity, and append-mode fcntl changes.

## Test/Build Signals
Compile signal is `CONFIG_SECURITY_TOMOYO` with LSM blob allocation. Runtime signals include boot log `TOMOYO Linux initialized`, securityfs presence, exec domain transitions, and denials/audits for file, mount, and socket operations.
