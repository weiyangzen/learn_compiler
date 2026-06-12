# Research: sources/linux/security/landlock/domain.c

## Purpose
Provides audit-specific domain metadata initialization and helpers for compactly attributing optional filesystem denials to domain layers.

## Important APIs and Data Structures
- `landlock_init_hierarchy_log()` fills audit fields of a new `landlock_hierarchy`.
- `struct landlock_details` is allocated with current PID, UID, command name, and executable path.
- `landlock_get_deny_masks()` maps denied optional access bits to newest denying layer indices in a `deny_masks_t`.
- Private helpers `get_current_exe()`, `get_current_details()`, and `get_layer_deny_mask()` support those exported functions.

## Control Flow
On domain creation, `landlock_init_hierarchy_log()` captures current executable details, allocates a unique domain ID, initializes log flags, and resets denial count. For optional access denial, `landlock_get_deny_masks()` walks layer masks from newest to oldest, records each newly denied optional right once, and packs its layer index into nibbles.

## Dependencies
Compiled with `CONFIG_AUDIT`. Depends on path resolution, current task credentials, PID references, `id.c`, access-mask constants, and KUnit when enabled.

## Integration Points
Called by `ruleset.c` when creating a merged domain. `fs.c` stores deny masks on opened files, and `audit.c` later decodes them for truncation/ioctl denials on already-open files.

## Risks
Executable path capture allocates variable-sized details and must handle tasks without `mm` or executable path. Deny-mask packing assumes optional rights are exactly the filesystem optional set and that max layers fit in four bits.

## Test/Build Signals
KUnit tests cover deny-mask packing. Runtime audit signals include stable nonzero domain IDs and allocation records containing pid, uid, exe, and comm.
