# Research: sources/linux/fs/ntfs/quota.h

## Purpose
`quota.h` exposes the NTFS quota out-of-date marker API.

## Important APIs/Data Structures
- `bool ntfs_mark_quotas_out_of_date(struct ntfs_volume *vol)` marks quota accounting stale when possible.
- The header includes `volume.h` so callers have `struct ntfs_volume`.

## Control Flow
No runtime control flow exists in the header. It exists so mount, superblock, or metadata mutation code can call the quota update function implemented in `quota.c`.

## Dependencies
The only direct dependency is `volume.h`. The implementation adds index and debug dependencies, but callers only need the volume type and function prototype.

## Integration Points
This header connects quota maintenance to broader NTFS volume management. It should be included where code needs to request Windows quota rescan behavior after Linux-side changes.

## Risks
The interface returns boolean rather than detailed errno, so callers can only distinguish success/failure at a coarse level. Callers should log or propagate failure context if quota freshness matters to their workflow.

## Test/Build Signals
Build signals are successful inclusion wherever quota maintenance is invoked. Runtime signals are driven by `quota.c`: true on successful/no-op marking and false when quota metadata cannot be opened or validated.
