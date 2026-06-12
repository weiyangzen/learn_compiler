# Research: sources/linux/fs/dlm/ast.c

## Purpose
Implements DLM asynchronous callback delivery for lock granted callbacks (CAST/AST) and blocking callbacks (BAST), including callback deduplication, delayed delivery during suspend, and optional workqueue-based dispatch.

## Important APIs/Data Structures
Public functions are `dlm_may_skip_callback`, `dlm_get_cb`, `dlm_add_cb`, `dlm_callback_start`, `dlm_callback_stop`, `dlm_callback_suspend`, and `dlm_callback_resume`. Key objects are `struct dlm_lkb`, `struct dlm_rsb`, `struct dlm_ls`, and allocated `struct dlm_callback` instances carrying lockspace ID, lock ID, callback flags, mode, status block fields, callback function pointers, astparam, and resource name.

## Control Flow
`dlm_add_cb` first routes userspace locks to `dlm_user_add_ast`. Kernel locks call `dlm_may_skip_callback` to suppress redundant BASTs or compatible blocking notifications and to update last-callback mode/time bookkeeping. If callbacks are delayed, `dlm_get_queue_cb` allocates a callback and appends it to `ls_cb_delay`; otherwise the callback either runs immediately in softirq mode or is queued to `ls_callback_wq`.

`dlm_run_callback` distinguishes BAST from CAST. BAST traces and calls `bastfn(astparam, mode)`. CAST traces, writes `lksb->sb_status` and `lksb->sb_flags`, and calls `astfn(astparam)`. Workqueue callbacks free their `struct dlm_callback` after execution. Suspend sets `LSFL_CB_DELAY` and flushes the callback workqueue; resume drains the delay list in batches of `MAX_CB_QUEUE`, either running callbacks directly or queueing work, then clears the delay flag when empty.

## Dependencies
Depends on DLM internal lock/resource/lockspace structures, `dlm_modes_compat`, callback allocation/freeing from memory helpers, userspace AST delivery, tracepoints, lockspace flags, spinlocks with bottom-half disabling, ordered workqueues, and LVB operation tables.

## Integration Points
Lock grant/conversion/cancel/recovery code calls `dlm_add_cb` when lock state changes require notification. Filesystem lockspaces can use a high-priority ordered workqueue unless configured for softirq callback execution. Userspace DLM locks integrate through `dlm_user_add_ast`.

## Risks
Skipping callbacks must not suppress semantically required BAST/CAST notifications. Callback delay/resume must preserve ordering and avoid running callbacks while recovery-sensitive operations are suspended. `ls_cb_lock` protects delay state; misuse could race with suspend/resume. CAST updates the caller's `lksb`, so callback lifetime and status block ownership must outlive delivery.

## Test/Build Signals
Build signal is `ast.o` linked into `dlm.o` and prototypes matching `ast.h`. Runtime signals include callbacks delivered in order, redundant BAST suppression logs only for safe cases, delayed queues drained on resume, workqueue allocation failure reported, and userspace locks receiving ASTs through user paths.
