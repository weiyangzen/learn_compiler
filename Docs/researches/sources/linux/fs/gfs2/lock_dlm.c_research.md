# Research: sources/linux/fs/gfs2/lock_dlm.c

## Purpose
`lock_dlm.c` adapts GFS2's generic glock lock-manager interface to the kernel DLM backend. It translates GFS2 lock states and flags into DLM modes, tracks lock request/reply timing statistics, handles asynchronous DLM callbacks, and coordinates clustered journal recovery through DLM lockspace recovery callbacks and control lock LVB state.

## Important APIs/Data Structures
- `gfs2_dlm_ops`: exported `struct lm_lockops` for the `lock_dlm` protocol. It wires mount, unmount, lock, unlock, cancel, first-mount completion, and recovery-result callbacks into the GFS2 lock layer.
- `gdlm_lock`, `gdlm_put_lock`, `gdlm_cancel`: core glock operations that call `dlm_lock`/`dlm_unlock`.
- `gdlm_ast` and `gdlm_bast`: DLM completion and blocking callbacks. They translate DLM status into GFS2 `LM_OUT_*` completions and glock demotion callbacks.
- `lm_lockstruct`: stores `ls_dlm`, recovery flags/generations, DLM sync lock LKSBS, control LVB data, journal-id recovery arrays, and mount identity.
- `control_lock` and `mounted_lock`: non-disk DLM locks used to serialize mount/recovery and identify first mounter state.
- `JID_BITMAP_OFFSET` and `ls_control_lvb`: define the control lock value block layout: generation followed by a journal-id bitmap.

## Control Flow
Lock requests enter through `gdlm_lock`, which maps GFS2 states with `make_mode`, determines whether the request can block, builds DLM flags with `make_flags`, optionally creates the DLM resource name for initial requests, and retries `dlm_lock` on `-EBUSY`. Completion arrives in `gdlm_ast`; successful initial locks clear `GLF_INITIAL`, failures reset `sb_lkid` when needed, and all outcomes complete the glock. Blocking callbacks in `gdlm_bast` request glock demotion to unlocked, deferred, or shared.

Mount setup enters `gdlm_mount`. It initializes recovery state, joins/creates the DLM lockspace with `gdlm_lockspace_ops`, and, when lockspace ops are available, runs `control_mount`. `control_mount` acquires `control_lock` and `mounted_lock` to decide whether this node is first mounter. The first mounter performs first recovery while holding both locks; later mounters wait for the control LVB generation to catch up and for all journal recovery bits to clear.

DLM recovery callbacks set up the clustered recovery state. `gdlm_recover_prep` marks DLM recovery active and blocks normal locks for mounted nodes. `gdlm_recover_slot` records failed slots as journal IDs. `gdlm_recover_done` advances the generation, records this node's journal ID on first callback, and queues `gfs2_control_func`. The control worker writes failed journal bits into the control LVB, consumes successful `recover_result` entries, calls `gfs2_recover_set` for journals requiring replay, and unblocks glocks once the latest generation has no outstanding bits.

## Dependencies
This file depends on Linux DLM APIs and data types (`dlm_new_lockspace`, `dlm_lock`, `dlm_unlock`, `dlm_release_lockspace`, `dlm_lksb`, `dlm_slot`). It uses GFS2 glock, superblock, sysfs, utility, and tracing infrastructure through `incore.h`, `util.h`, `sys.h`, and `trace_gfs2.h`. Recovery handoff depends on `gfs2_recover_set`, glock thawing, and lock-manager constants defined in shared GFS2 headers.

## Integration Points
- Mounted from `ops_fstype.c` through `gfs2_lm_mount` when `lockproto=lock_dlm`.
- Provides `lm_lock`/`lm_put_lock`/`lm_cancel` for the glock core.
- Reports journal recovery outcomes through `lm_recovery_result`, invoked by recovery code after journal replay attempts.
- Uses `gfs2_control_wq`, allocated in `main.c`, to process recovery control outside DLM callback context.
- Coordinates with `recovery.c`: the control worker schedules failed journal recovery and consumes `LM_RD_SUCCESS`/`LM_RD_GAVEUP` results.

## Risks
- Recovery generation and bitmap handling is concurrency-sensitive. Incorrect `ls_recover_block`/`ls_recover_start` comparisons can unblock locks too early or cause unnecessary waiting.
- LVB updates require correct `DLM_LKF_VALBLK` use. Missing the flag can lose generation or journal bitmap state.
- Initial glock failures must reset stale `sb_lkid` values; otherwise later unlock/convert operations could target invalid DLM locks.
- `SDF_SKIP_DLM_UNLOCK` only skips explicit unlocks when LVB preservation is not required; skipping exclusive LVB unlocks would lose DLM value block state.
- Recovery array sizing depends on DLM slots and journal-id mapping (`jid = slot - 1`), so out-of-range callbacks are treated as errors.

## Test/Build Signals
- Build requires `CONFIG_GFS2_FS_LOCKING_DLM` paths to compile DLM-specific ops into the mount protocol table.
- Runtime signals include `fs_info`/`fs_err` messages for mount control, generation waits, recovery scheduling, and lockspace errors.
- Tracepoints capture lock timing through `trace_gfs2_glock_lock_time`.
- Healthy clustered mount should show lockspace join, first-mount or later-mount control flow, journal recovery completion, and eventual `gfs2_glock_thaw` after recovery generations clear.
