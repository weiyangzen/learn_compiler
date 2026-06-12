# Research: sources/linux/security/commoncap.c

## Purpose
`commoncap.c` implements the common Linux capability LSM. It handles capability checks, ptrace restrictions, capget/capset, file capability xattrs, exec-time capability computation, setuid fixups, scheduler/ioprio/nice checks, `prctl()` capability operations, memory overcommit privilege, and low mmap address checks.

## Important APIs/Data Structures
- `cap_capable()` and `cap_capable_helper()` implement namespace-aware capability checks.
- `cap_ptrace_access_check()` and `cap_ptrace_traceme()` enforce capability rules for ptrace.
- `cap_capget()` and `cap_capset()` implement capability syscalls.
- `cap_inode_need_killpriv()`, `cap_inode_killpriv()`, `cap_inode_getsecurity()`, `cap_inode_setxattr()`, and `cap_inode_removexattr()` handle file capability xattrs.
- `get_vfs_caps_from_disk()`, `get_file_caps()`, `bprm_caps_from_vfs_caps()`, and `cap_bprm_creds_from_file()` compute exec credentials.
- `cap_task_fix_setuid()` and `cap_task_prctl()` update credentials for setuid and prctl operations.
- `DEFINE_LSM(capability)` registers the capability hooks.

## Control Flow
Capability checks walk from the target user namespace toward the caller's credential namespace and succeed if the effective capability is present at the right level. Ptrace checks compare capability supersets, dumpability, and `CAP_SYS_PTRACE` in the target namespace.

File capability paths validate v2/v3 xattr headers, map rootids through mount idmaps and user namespaces, expose security xattrs, convert namespace capability xattrs on write, and remove privilege xattrs when file changes require it.

During exec, `cap_bprm_creds_from_file()` gathers file capabilities, handles privileged root semantics, computes new permitted/effective/ambient sets, applies securebits and no-new-privs constraints, detects unsafe non-root effective raises, and sets secureexec when needed. Setuid and prctl paths then maintain capability invariants across UID changes and explicit capability operations.

## Dependencies
- Kernel credentials, user namespaces, mount idmapping, xattrs, binfmt exec state, securebits, ptrace, scheduler, VM, audit, and capability tracepoints.
- UAPI capability xattr formats and LSM hook definitions.
- `commoncap_test.c` is included under the file's KUnit/test configuration path.

## Integration Points
- Registered as the built-in `capability` LSM and used by other LSMs as a common baseline.
- Filesystems call the inode xattr helpers for `security.capability`.
- Exec credential preparation depends on this file before a new program runs.
- AppArmor policy code calls `cap_capable()` directly for policy administration checks.

## Risks
- Capability math spans user namespaces, file namespaces, securebits, ambient capabilities, and no-new-privs; small changes can create privilege escalation or regression.
- v2/v3 file capability conversion with idmapped mounts is subtle and covered by focused tests.
- Exec-time handling of setuid-root mixed with file capabilities has warning and compatibility paths.
- xattr set/remove permission checks must prevent unprivileged creation or deletion of effective file capabilities.
- The file includes its KUnit tests conditionally, so compile paths differ with test config.

## Test/Build Signals
- Build should register `DEFINE_LSM(capability)` and include test code when the relevant KUnit configuration enables it.
- Runtime tracepoints include capability check events.
- KUnit coverage in `commoncap_test.c` targets root identity mapping helpers.
- Functional tests should cover capset constraints, file capability xattrs on idmapped mounts, exec with setuid and file caps, ambient capability clearing, ptrace capability checks, and `PR_CAPBSET_DROP`.
