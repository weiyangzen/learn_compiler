# Research: sources/linux/fs/xfs/scrub/symlink_repair.c

## Purpose
This file repairs corrupt XFS symlink targets. It salvages valid target bytes when possible, substitutes a deliberately nonresolving dummy target when not, writes the replacement target into a hidden temporary symlink, atomically exchanges data forks, and cleans up old remote blocks.

## Important APIs/data structures
Public entry points are `xrep_setup_symlink` and `xrep_symlink`. Salvage helpers handle remote blocks (`xrep_symlink_salvage_remote`) and inline fork data (`xrep_symlink_salvage_inline`). Rebuild/exchange helpers include `xrep_symlink_rebuild`, `xrep_symlink_swap`, `xrep_symlink_swap_prep`, and `xrep_symlink_reset_fork`. The repair uses `struct xrep_tempexch` in `sc->buf` after the target buffer is no longer needed.

## Control flow
Setup creates an unlinkable temp symlink and reserves enough space for a maximum symlink plus worst-case bmap btree exchange overhead. Repair requires rmapbt and exchange-range support, salvages the target if scrub did not already report corruption, validates exact length with `strlen == i_disk_size`, falls back to `DUMMY_TARGET`, writes the replacement to the temp symlink, commits, allocates an exchange transaction, swaps forks or copies local data directly when both fit, reaps old remote blocks, resets the temp symlink to `"?"`, and commits.

## Dependencies
The file depends on symlink remote block format and verifiers, bmap conversion, quota reservation, temp file and tempexch helpers, repair transaction helpers, and tracepoints from `trace.h`.

## Integration points
`symlink.c` calls `xrep_setup_symlink` during scrub setup. `scrub.c` dispatches `xrep_symlink` for `XFS_SCRUB_TYPE_SYMLINK`. `tempfile.c` supplies temporary symlink creation, local-fork copyout, and atomic mapping exchange.

## Risks
Repair intentionally may expose the old target to concurrent `readlink` while rebuilding because VFS readlink does not take IOLOCK. Remote salvage must stop when headers are not trustworthy. Local-to-remote promotion must log CRC owner updates correctly. The fallback target is long by design to avoid resolving to an existing path.

## Test/build signals
Requires `CONFIG_XFS_ONLINE_REPAIR`, rmapbt, and exchange-range support. Test signals include successful repair of inline and remote symlinks, fallback replacement when content is unrecoverable, old block reaping, `xrep_symlink_*` tracepoints, and a clean follow-up symlink scrub.
