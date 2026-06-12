# Research: sources/linux/security/landlock/limits.h

## Purpose
Defines Landlock implementation limits and derived masks for filesystem rights, network rights, scopes, and `restrict_self` flags.

## Important APIs and Data Structures
- `LANDLOCK_MAX_NUM_LAYERS` is 16.
- `LANDLOCK_MAX_NUM_RULES` is `U32_MAX`.
- `LANDLOCK_MASK_ACCESS_FS`, `LANDLOCK_MASK_ACCESS_NET`, `LANDLOCK_MASK_SCOPE`, and `LANDLOCK_MASK_RESTRICT_SELF` derive from latest UAPI bits.
- `LANDLOCK_NUM_ACCESS_FS`, `LANDLOCK_NUM_ACCESS_NET`, and `LANDLOCK_NUM_SCOPE` are constant hweights.

## Control Flow
Headers and C files use these masks for validation, bitfield widths, layer arrays, and static assertions. New UAPI rights update the `LANDLOCK_LAST_*` definitions to expand masks.

## Dependencies
Depends on UAPI Landlock definitions and kernel bitops/limits.

## Integration Points
Used by access masks, ruleset layer bounds, credential audit fields, filesystem and network enforcement, and syscall validation outside this subset.

## Risks
Forgetting to update `LANDLOCK_LAST_*` when adding a UAPI right would make the right unhandled internally. Increasing max layers affects stack usage and denial-mask packing.

## Test/Build Signals
Compile-time assertions in `access.h`, `cred.h`, `fs.h`, and `ruleset.c` validate many of these limits. KUnit tests indirectly exercise layer-bound assumptions.
