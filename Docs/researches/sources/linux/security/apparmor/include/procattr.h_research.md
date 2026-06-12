# Research: sources/linux/security/apparmor/include/procattr.h

## Purpose
This header declares the AppArmor `/proc/<pid>/attr/` and LSM attribute interface helpers used to read and change task confinement state.

## Important APIs/data structures
`aa_getprocattr()` formats a label into a string, optionally including a newline for procfs compatibility. `aa_setprocattr_changehat()` parses and applies change-hat commands from a user-provided argument buffer and flags.

## Control flow
Get-attribute flow resolves the relevant label, formats it with `aa_getprocattr()`, and returns the string to userspace. Set-attribute flow parses commands in `lsm.c`, then dispatches change-hat requests to `aa_setprocattr_changehat()` or profile changes to domain helpers.

## Dependencies
It references `struct aa_label` and uses basic kernel string/buffer conventions through its callers. Domain transition flags come from `domain.h`.

## Integration points
`lsm.c` calls `aa_getprocattr()` from `getselfattr` and `getprocattr`, and calls `aa_setprocattr_changehat()` from current-attribute writes. `task.h` holds previous/onexec state exposed by these attributes.

## Risks
Process attribute input must be NUL-terminated or safely duplicated before parsing. Formatting must respect namespace visibility and requested newline behavior. Change-hat parsing handles tokens/cookies, so accepting malformed buffers could allow incorrect transitions.

## Test/build signals
Runtime signals include correct output for `current`, `prev`, and `exec` attributes; successful `changehat`/`permhat`; and denials/audits for malformed or unauthorized setprocattr commands.
