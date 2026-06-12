# Research: sources/linux/fs/xfs/scrub/repair.h

## Purpose
This header declares XFS online repair entry points and shared helper APIs used by scrub and repair implementations. It also provides no-op or unsupported stubs when online repair, realtime, or quota support is not compiled in.

## Important APIs/Data Structures
The header exposes repair dispatch (`xrep_attempt`, `xrep_will_attempt`), transaction helpers, reservation calculators, btree root discovery (`struct xrep_find_ag_btree`), cursor setup helpers, metadata inode helpers, and per-scrub-type repair functions such as `xrep_rmapbt`, `xrep_refcountbt`, `xrep_rtbitmap`, `xrep_rtrmapbt`, and `xrep_rtrefcountbt`. `xrep_trans_commit` is an inline helper that commits and clears `sc->tp`.

## Control Flow
The header is organized around feature gates. With `CONFIG_XFS_ONLINE_REPAIR`, it declares real helpers and repairers. Without it, `xrep_will_attempt` still reports that repair would be attempted for forced rebuild or corrupt metadata, but `xrep_attempt` and repair functions return `-EOPNOTSUPP`. Realtime and quota sections similarly declare real functions when enabled and stubs otherwise.

## Dependencies
It depends on scrub context types, XFS quota definitions, AG reservation types, bitmap forward declarations, and XFS metadata types. Implementations live in repair-specific C files throughout scrub.

## Integration Points
Every scrub setup function in this file group includes this header to decide whether repair setup should run and to call repair helpers. Operation tables use the declared repairers. Other scrubbers call the xref and setup functions declared here indirectly through common scrub infrastructure.

## Risks
Configuration stubs must preserve call signatures and semantics closely enough that callers do not need extensive `#ifdef`s. A mismatch between declarations and implementation feature gates can break builds for reduced configurations.

## Test/Build Signals
Compile coverage should include online repair on/off, realtime on/off, and quota on/off builds. Runtime no-repair builds should return `-EOPNOTSUPP` from repair attempts while still allowing scrub-only execution.
