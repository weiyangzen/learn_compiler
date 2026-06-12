# Research: sources/linux/security/tomoyo/realpath.c

## Purpose
Converts kernel paths and binary names into TOMOYO's stable, escaped pathname representation for policy keys and audit records.

## Important APIs/Data Structures
`tomoyo_encode2()`, `tomoyo_encode()`, `tomoyo_realpath_from_path()`, and `tomoyo_realpath_nofollow()` allocate escaped strings that callers must free. Internal helpers choose absolute, dentry-local, proc-self, filesystem-prefixed, or device-prefixed path forms.

## Control Flow
`tomoyo_realpath_from_path()` repeatedly grows a buffer, obtains a dentry-specific, absolute, or local path depending on filesystem capabilities, then encodes unsafe bytes and backslashes. `tomoyo_realpath_nofollow()` resolves a pathname with `kern_path()` and delegates to the path variant.

## Dependencies
Uses VFS path APIs including `d_absolute_path()`, `dentry_path_raw()`, `d_dname`, `kern_path()`, `path_put()`, superblock magic/flags, procfs pid namespace helpers, and TOMOYO OOM warning support.

## Integration Points
Path permission checks and utility routines use these names through TOMOYO path-info structures. Network UNIX-address auditing also relies on the same escaping convention via `tomoyo_encode2()`.

## Risks
Buffer growth loops rely on VFS returning errors until the buffer is large enough; unexpected persistent errors can retry until allocation fails. Filesystems without rename support and procfs pid rewriting are policy-visible behaviors, so changes can alter existing policy matching.

## Test/Build Signals
Compile signal is TOMOYO security build. Runtime checks should compare policy/audit names for ordinary files, directories with trailing slash, proc self paths, sockets/pipes using `d_dname`, and names containing spaces, control bytes, or backslashes.
