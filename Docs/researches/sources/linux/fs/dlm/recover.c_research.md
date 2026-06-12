# Research: sources/linux/fs/dlm/recover.c

## Purpose
This file implements core DLM recovery algorithms after membership changes: recovery barriers, slot synchronization waits, master remapping, lock-copy reconstruction, LVB recovery, conversion cleanup, grant marking, and inactive resource cleanup.

## Important APIs/Data Structures
Public functions include `dlm_wait_function()`, `dlm_recover_members_wait()`, `dlm_recover_directory_wait()`, `dlm_recover_locks_wait()`, `dlm_recover_done_wait()`, `dlm_recover_masters()`, `dlm_recover_master_reply()`, `dlm_recover_locks()`, `dlm_recovered_lock()`, `dlm_recover_rsbs()`, and `dlm_clear_inactive()`. It uses `ls_recover_status`, `ls_recover_list`, `ls_recover_xa`, `struct dlm_rsb`, and `struct dlm_lkb` state flags such as `RSB_NEW_MASTER`, `RSB_NEW_MASTER2`, `RSB_RECOVER_LVB_INVAL`, and `RSB_RECOVER_GRANT`.

## Control Flow
Barrier waits use the lowest nodeid as an aggregator: the low node polls all members for a status bit and sets the matching `_ALL` bit, while other nodes poll the low node. Master recovery scans active resources, identifies resources whose old master departed, either resolves the new master locally or sends async lookup rcoms, and waits for the xarray of pending replies to empty. Lock recovery sends all local lock copies for remastered resources and waits for per-resource recovered counts to reach zero. Final RSB recovery fixes LVB validity/content, adjusts incompatible PR/CW conversions, marks resources needing grants, and clears recovery flags.

## Dependencies
It depends on member slot APIs, rcom status/lookup/lock-copy APIs, directory hashing, lock recovery helpers, DLM waitqueues, xarray, RCU-safe resource references, and lockspace recovery flags.

## Integration Points
`recoverd.c` orchestrates these routines in the full recovery sequence. `rcom.c` calls `dlm_recover_master_reply()` and lock-copy completion helpers on incoming replies. `member.c` supplies membership and slot state used by the barrier logic. Lock code consumes flags set here to resend requests and grant recovered locks.

## Risks
Recovery waits must abort promptly on `LSFL_RECOVER_STOP` while also cleaning pending lists/xarrays to avoid leaked RSB references. The same `ls_recover_list_count` field is used with list and xarray recovery tracking, so lock discipline matters. LVB recovery chooses contents from surviving locks and may invalidate values when only weak locks remain; mistakes here become application-visible data consistency bugs.

## Test/Build Signals
Build signals include xarray, lock, dir, rcom, and member helper compatibility. Runtime signals include barrier progress through `NODES`, `DIR`, `LOCKS`, and `DONE`, pending master lookup xarray draining, recovered lock counts reaching zero, correct LVB validity after master loss, no warnings about recover list counts, and inactive RSBs being removed after recovery.
