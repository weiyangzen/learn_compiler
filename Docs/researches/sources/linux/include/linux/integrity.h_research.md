# Research: sources/linux/include/linux/integrity.h

## Purpose
Defines shared integrity subsystem status values and inode attribute snapshot helpers.

## Important APIs/Data Structures
`enum integrity_status` represents pass/fail/no-label/no-xattrs/unknown states. `struct integrity_inode_attributes` stores uid, gid, mode, and xattr name/value metadata; inline helpers store current attributes and detect changes.

Structures: `struct integrity_inode_attributes`.
Enums: `enum integrity_status`.
Representative prototypes/inlines: `extern void __init integrity_load_keys(void);`; `!inode_eq_iversion(inode, attrs->version));`.

## Control Flow
Integrity code snapshots inode attributes, later compares them to detect metadata changes relevant to appraisal or measurement decisions.

## Dependencies
- Direct includes: `linux/fs.h`, `linux/iversion.h`.
- Configuration gates observed: `CONFIG_INTEGRITY`.

## Integration Points
Used by IMA/EVM integrity code and key-loading hooks gated by `CONFIG_INTEGRITY`.

## Risks
The helpers compare captured metadata only; callers must manage xattr buffers and locking around inode state changes.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
