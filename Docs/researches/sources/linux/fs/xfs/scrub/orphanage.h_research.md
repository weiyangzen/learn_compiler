# Research: sources/linux/fs/xfs/scrub/orphanage.h

## Purpose
This header declares the online repair orphanage and adoption interfaces used to reconnect orphaned files under `/lost+found`.

## Important APIs/Data Structures
Under `CONFIG_XFS_ONLINE_REPAIR`, it declares orphanage creation, locking, release, adoption resource allocation, adoption name computation, adoption move, and transaction roll helpers. `struct xrep_adoption` records the scrub context, selected `xfs_name`, parent-pointer args, block reservations, and whether to bump the child link count.

## Control Flow
The inline `xrep_orphanage_try_create` wraps `xrep_orphanage_create` for repair setup. It treats missing, non-directory, and no-space orphanage outcomes as non-fatal setup results so repair can continue but skip adoption when unavailable.

## Dependencies
The header depends on `struct xfs_scrub`, `struct xfs_name`, `struct xfs_parent_args`, and online repair configuration. Without online repair, `struct xrep_adoption` is empty and `xrep_orphanage_rele` is a no-op.

## Integration Points
Nlinks and parent repair include this header to stage orphanage moves. The helpers are expected to cooperate with scrub context fields `sc->orphanage` and `sc->orphanage_ilock_flags`.

## Risks
Conditional compilation changes the available API surface. Callers must only rely on adoption operations when online repair is enabled and `xrep_orphanage_can_adopt` succeeds.

## Test/Build Signals
Build signals include successful compilation in both online-repair and no-online-repair configurations. Runtime signals are mostly produced by `orphanage.c` tracepoints and repair call paths.
