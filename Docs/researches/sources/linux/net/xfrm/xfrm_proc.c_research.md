# Research: sources/linux/net/xfrm/xfrm_proc.c

## Purpose

`xfrm_proc.c` exposes per-network-namespace XFRM statistics through `/proc/net/xfrm_stat` when XFRM statistics support is enabled by the caller. It is a small procfs/seq-file adapter around the per-CPU `linux_xfrm_mib` counters maintained by the broader XFRM stack.

## Important APIs and Data Structures

- `xfrm_mib_list[]` maps human-readable proc output names such as `XfrmInError`, `XfrmOutNoStates`, `XfrmAcquireError`, and `XfrmOutNoQueueSpace` to `LINUX_MIB_XFRM*` counter indexes.
- `xfrm_statistics_seq_show()` is the seq-file show callback. It refreshes state offload stats with `xfrm_state_update_stats(net)`, batches per-CPU SNMP counter reads with `snmp_get_cpu_field_batch_cnt()`, and prints one counter per line.
- `xfrm_proc_init()` creates the per-net proc entry with `proc_create_net_single("xfrm_stat", 0444, net->proc_net, ...)`.
- `xfrm_proc_fini()` removes the proc entry from `net->proc_net`.

## Control Flow

Per-net XFRM statistics initialization in `xfrm_policy.c` allocates `net->mib.xfrm_statistics`, then calls `xfrm_proc_init()`. A read of `/proc/net/xfrm_stat` invokes `xfrm_statistics_seq_show()` with `seq->private` set to the `struct net`. The show function zeroes a stack buffer sized to `xfrm_mib_list`, refreshes XFRM state counters, folds per-CPU SNMP fields into the buffer, and emits aligned name/value rows. Per-net cleanup calls `xfrm_proc_fini()` to remove the proc node before freeing the per-CPU statistics area.

## Dependencies

This file depends on procfs, seq-file, SNMP per-CPU counter helpers, and `net/xfrm.h` for `struct net` XFRM fields and `xfrm_state_update_stats()`. It assumes the caller has allocated `net->mib.xfrm_statistics`; allocation and freeing are not done here.

## Integration Points

- `xfrm_policy.c` calls `xfrm_proc_init()` and `xfrm_proc_fini()` from XFRM per-net statistics setup/teardown.
- XFRM packet, policy, state, replay, and lookup paths increment the `LINUX_MIB_XFRM*` counters listed here.
- `xfrm_state_update_stats()` bridges device/offload state accounting into the values shown to userspace.
- Userspace diagnostics read `/proc/net/xfrm_stat` to observe IPsec/XFRM drop, error, acquire, and queue counters.

## Risks

- The proc output is only as complete as `xfrm_mib_list[]`; new XFRM MIB counters need a matching entry here to become visible.
- The stack buffer depends on `ARRAY_SIZE(xfrm_mib_list)` matching the list passed to `snmp_get_cpu_field_batch_cnt()`.
- Calling `xfrm_state_update_stats()` during proc reads means slow or device-dependent state-stat updates can affect read latency.
- Init failure returns `-ENOMEM`; callers must free per-CPU statistics on that error, which `xfrm_policy.c` does.

## Test/Build Signals

- Build with `CONFIG_XFRM_STATISTICS` and procfs enabled.
- Confirm `/proc/net/xfrm_stat` appears in init netns and other netns instances after XFRM netns initialization.
- Generate known XFRM errors or state/policy activity and verify the relevant named counters change.
- Repeatedly create and destroy network namespaces while reading `xfrm_stat` to catch proc lifetime or per-net private-data issues.
