# Research: sources/linux/fs/gfs2/recovery.h

## Purpose
`recovery.h` declares the GFS2 journal recovery interface shared by mount, log operations, DLM recovery coordination, and journal scanning code. It also defines the circular journal block increment helper.

## Important APIs/Data Structures
- `gfs2_recovery_wq`: global recovery workqueue.
- `gfs2_replay_incr_blk`: inline helper to increment a journal block and wrap at `jd_blocks`.
- `gfs2_replay_read_block`: read a journal logical block during replay.
- `gfs2_revoke_add`, `gfs2_revoke_check`, `gfs2_revoke_clean`: replay revoke-list operations.
- `gfs2_recover_journal` and `gfs2_recover_func`: schedule and execute journal recovery.
- `__get_log_header`: validate/extract a log header from raw on-disk data.
- `gfs2_log_pointers_init`: initialize active log pointers after own-journal recovery.

## Control Flow
Recovery callers schedule work with `gfs2_recover_journal`; the work function scans log descriptors and uses revoke helpers to determine replay eligibility. Descriptor scanners and journal head search use `gfs2_replay_incr_blk` for circular journal traversal.

## Dependencies
The header depends on `incore.h` for GFS2 core structures and journal descriptor types. It assumes buffer-head and on-disk log header structures are visible to including files.

## Integration Points
- Included by `recovery.c`, `lops.c`, `ops_fstype.c`, `lock_dlm.c`, and `main.c`.
- `lops.c` calls revoke helpers and block increment logic during descriptor replay.
- `ops_fstype.c` calls recovery APIs during mount and first-mounter recovery.
- `lock_dlm.c` indirectly relies on recovery result reporting from the implementation.

## Risks
- The wrap helper mutates the caller's block pointer; callers must pass journal-relative block numbers.
- Revoke APIs are recovery-pass state and should be cleaned with `gfs2_revoke_clean` after scanning.
- `__get_log_header` accepts raw on-disk data; callers must provide a block-sized, accessible buffer.

## Test/Build Signals
- Build should validate prototypes across recovery, lops, and mount files.
- Recovery tests should exercise journal wraparound, revoke add/check/clean, and own-journal pointer initialization.
