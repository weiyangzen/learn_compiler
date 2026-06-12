# Research: sources/linux/kernel/uid16.c

## Purpose

`uid16.c` provides legacy 16-bit UID/GID syscall wrappers. It converts old 16-bit user/group IDs to modern kernel IDs for setters and converts current credentials or group lists back to 16-bit values for legacy getters.

## Important APIs/Data Structures

- Syscall wrappers include `chown16`, `lchown16`, `fchown16`, `set*id16`, `getresuid16`, `getresgid16`, `getgroups16`, `setgroups16`, and simple `getuid16`/`getgid16` variants.
- `groups16_to_user()` and `groups16_from_user()` translate supplementary groups.
- Conversion helpers used include `low2highuid()`, `high2lowuid()`, `low2highgid()`, `high2lowgid()`, `make_kgid()`, and namespace-aware `from_kuid_munged()`/`from_kgid_munged()`.

## Control Flow

Setter syscalls translate 16-bit IDs upward and delegate to shared credential or ownership helpers such as `__sys_setuid()` and `ksys_chown()`. Getter syscalls read current credentials, map kernel IDs through the current user namespace, truncate/munge to legacy IDs, and write them to user pointers with `put_user()`.

Group retrieval validates the requested array size, converts each group to legacy form, and copies it out. Group setting checks `may_setgroups()`, allocates a `group_info`, copies and validates each legacy ID as a namespace-valid `kgid_t`, sorts the group list, installs it, and drops the temporary reference.

## Dependencies

The file depends on syscall declaration macros, credential and group APIs, highuid conversion helpers, user namespace ID mapping, user access helpers, and the local declarations in `uid16.h`.

## Integration Points

These wrappers integrate older ABI entry points with the modern shared UID/GID implementation. They rely on `uid16.h` for internal shared syscall helpers and on the current user namespace for exported legacy values.

## Risks

Legacy truncation can collapse unmappable or large IDs into overflow/low values. User-pointer writes can partially fail, returning `-EFAULT` after earlier values were written. `setgroups16()` must validate every converted group before installing to avoid invalid kernel group IDs.

## Test/Build Signals

Build coverage depends on architectures exposing 16-bit compatibility syscalls. Runtime checks include setting and reading IDs around 16-bit boundaries, invalid group IDs in a user namespace, too-small `getgroups16()` buffers, and user pointer fault handling.
