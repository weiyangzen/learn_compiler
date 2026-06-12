# Research: sources/linux/fs/dlm/member.c

## Purpose
This file manages DLM lockspace membership across recovery cycles: adding/removing members, assigning stable slot numbers, reporting membership changes to lockspace users, starting/stopping lockspaces, and kicking the recovery daemon.

## Important APIs/Data Structures
Important exported APIs include `dlm_ls_stop()`, `dlm_ls_start()`, `dlm_recover_members()`, `dlm_slots_assign()`, `dlm_slots_copy_in()`, `dlm_slots_copy_out()`, `dlm_is_member()`, `dlm_is_removed()`, and `dlm_lsop_recover_done()`. It manipulates `struct dlm_member`, `struct dlm_recover`, `struct dlm_config_node`, `struct dlm_slot`, `struct rcom_config`, and `struct rcom_slot`.

## Control Flow
`dlm_ls_stop()` blocks receive processing, marks recovery stopped, activates the requestqueue, suspends the recovery daemon, clears slot state, and calls `recover_prep` once when transitioning from running. `dlm_ls_start()` reads the configured node list, installs a new `dlm_recover` argument block with a fresh sequence, and wakes `dlm_recoverd`. During recovery, `dlm_recover_members()` moves departed members to `ls_nodes_gone`, reports failed slots, removes midcomms membership, adds new members, recomputes the low nodeid and weighted node array, then pings all members with status rcoms. Slot helpers either assign slots on the low node or copy assigned slots from the low node.

## Dependencies
The file depends on configfs node snapshots from `config`, recovery status/RPCs from `recover.c` and `rcom.c`, midcomms/lowcomms connection management, lockspace callbacks, and DLM flag/lock primitives in `dlm_internal.h`.

## Integration Points
`recoverd.c` calls `dlm_recover_members()` early in recovery and calls `dlm_lsop_recover_done()` after success. `recover.c` calls the slot helpers while waiting for all nodes. `rcom.c` serializes slot/config information into recovery status replies. `lockspace` operations invoke `dlm_ls_stop()` and `dlm_ls_start()` around cluster membership events.

## Risks
Membership transitions must be reported to midcomms and lockspace callbacks even if later recovery work aborts. Slot stability is guarded by generation and previous-slot checks, but any mismatch can break user-visible recovery-slot semantics. Stop/start sequencing uses several flags and locks; ordering bugs can let normal messages bypass the requestqueue or leave `ls_in_recovery` held.

## Test/Build Signals
Build signals include matching declarations in `member.h` and availability of config/midcomms/recovery helpers. Runtime signals include correct add/remove member logs, stable slot generations, successful ping status exchange, requestqueue activation during stops, recovery daemon wakeups on starts, and lockspace callbacks receiving accurate slot arrays after recovery.
