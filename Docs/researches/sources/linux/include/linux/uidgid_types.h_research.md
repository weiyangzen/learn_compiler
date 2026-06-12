# Research: sources/linux/include/linux/uidgid_types.h

## Purpose
This minimal header defines the opaque kernel UID and GID wrapper types used throughout the kernel to avoid confusing userspace IDs with kernel-internal IDs.

## Important APIs/Data Structures
`kuid_t` wraps a `uid_t val`; `kgid_t` wraps a `gid_t val`. The field is intentionally simple so inline helpers in `uidgid.h` can compare, initialize, and translate values without pulling in heavier namespace definitions.

## Control Flow
There is no runtime control flow. The file only declares two typedefs guarded by an include guard.

## Dependencies
It includes `linux/types.h` for `uid_t` and `gid_t`.

## Integration Points
It is included by `uidgid.h` and by any code that needs to store typed IDs without needing conversion helpers.

## Risks
The wrappers are not opaque enough to prevent all misuse because the `val` field is visible. Correct callers should prefer helper APIs from `uidgid.h`.

## Test/Build Signals
Build signals are broad because credential, namespace, and filesystem structures embed these types. Type mismatch warnings in code review or compiler diagnostics are the intended safety signal.
