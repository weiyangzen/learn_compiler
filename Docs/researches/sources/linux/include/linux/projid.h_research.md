# Research: sources/linux/include/linux/projid.h

## Purpose
Defines typed project identifiers so kernel-internal project IDs can be distinguished from userspace project ID values, especially across user namespaces.

## Important APIs/Data Structures
`projid_t` is the userspace-facing integer type. `kprojid_t` wraps an internal value. Helpers include `__kprojid_val()`, `KPROJIDT_INIT()`, `projid_eq()`, `projid_lt()`, `projid_valid()`, `make_kprojid()`, `from_kprojid()`, `from_kprojid_munged()`, and `kprojid_has_mapping()`.

## Control Flow
With `CONFIG_USER_NS`, conversions are external namespace-aware functions. Without user namespaces, conversion is identity mapping and `from_kprojid_munged()` maps `-1` to `OVERFLOW_PROJID`.

## Dependencies
Depends on `linux/types.h` and references `struct user_namespace` plus `init_user_ns`.

## Integration Points
Filesystems and quota/project-ID code use this type layer when storing or reporting project ownership.

## Risks
Confusing `projid_t` and `kprojid_t` bypasses namespace translation. Callers must test mappings before exposing IDs to userspace.

## Test/Build Signals
Builds with and without `CONFIG_USER_NS`, plus filesystem project quota tests across nested user namespaces, exercise the key paths.
