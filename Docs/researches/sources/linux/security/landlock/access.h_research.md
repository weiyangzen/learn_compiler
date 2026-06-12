# Research: sources/linux/security/landlock/access.h

## Purpose
Defines Landlock access-mask storage, helper types, and access-right invariants shared by filesystem, network, ruleset, audit, and credential code.

## Important APIs and Data Structures
- `access_mask_t` is a `u32` used for filesystem, network, and scope masks.
- `struct access_masks` splits masks into packed `fs`, `net`, and `scope` bitfields.
- `union access_masks_all` enables whole-mask comparisons and unions.
- `struct layer_access_masks` stores unfulfilled access rights per policy layer.
- `deny_masks_t` stores compact layer IDs for optional filesystem denials.
- `_LANDLOCK_ACCESS_FS_INITIALLY_DENIED` and `_LANDLOCK_ACCESS_FS_OPTIONAL` define special handling for `REFER`, `TRUNCATE`, and `IOCTL_DEV`.

## Control Flow
Most code initializes per-layer masks, clears bits as rules grant access, and checks for all-zero matrices. `landlock_upgrade_handled_access_masks()` adds initially-denied access rights to handled filesystem masks when a layer handles any filesystem access.

## Dependencies
Depends on UAPI Landlock rights from `<uapi/linux/landlock.h>` and local limits from `limits.h`.

## Integration Points
Used by `ruleset.h` for layer storage, `fs.c` and `net.c` for access checks, `cred.h` for subject applicability, and audit/domain code for denial attribution.

## Risks
Static assertions encode assumptions: max layers must be a power of two, all rights must fit in `u32`, and optional denial packing must fit in `u8`. Adding new access families or optional rights requires updating these invariants.

## Test/Build Signals
Compile-time static assertions are the primary build signal. KUnit coverage in `domain.c`, `audit.c`, and `fs.c` indirectly tests layer mask and denial-mask behavior.
