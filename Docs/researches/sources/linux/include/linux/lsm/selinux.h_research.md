# Research: sources/linux/include/linux/lsm/selinux.h

## Purpose
Defines the SELinux portion of generic LSM property storage.

## Important APIs/Data Structures
`struct lsm_prop_selinux` contains `u32 secid` only under `CONFIG_SECURITY_SELINUX`.

## Control Flow
No local runtime flow exists. Generic security code can store SELinux secids in this conditional field.

## Dependencies
Includes `linux/types.h` for `u32`.

## Integration Points
Used by LSM property aggregation and hooks that need to expose SELinux object or subject identifiers alongside other LSMs.

## Risks
The field is absent without SELinux. Callers must guard access and avoid assuming that a single `secid` can represent all active LSMs.

## Test/Build Signals
Build with SELinux enabled and disabled. Runtime checks should validate that secids are populated and translated correctly in hooks that expose security contexts.
