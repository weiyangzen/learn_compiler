# Research: sources/linux/net/rds/ib_sysctl.c

## Purpose
`ib_sysctl.c` registers tunables under `net/rds/ib` for RDS/IB work-request sizing, unsignaled send batching, receive-buffer allocation limits, and a legacy flow-control knob.

## Important APIs/Data Structures
Global tunables include `rds_ib_sysctl_max_send_wr`, `rds_ib_sysctl_max_recv_wr`, `rds_ib_sysctl_max_recv_allocation`, `rds_ib_sysctl_max_unsig_wrs`, and `rds_ib_sysctl_flow_control`. The file defines `rds_ib_sysctl_table`, `rds_ib_sysctl_init`, and `rds_ib_sysctl_exit`, with `rds_ib_sysctl_hdr` holding the registered table handle.

## Control Flow
Initialization calls `register_net_sysctl(&init_net, "net/rds/ib", rds_ib_sysctl_table)` and returns `-ENOMEM` if registration fails. Exit unregisters the table if it was registered. Min/max handlers constrain send/receive WR counts to at least one and unsignaled WRs to `[1, 64]`; max receive allocation has no explicit bound in this file.

## Dependencies
The file includes `ib.h`, which supplies default constants and `RDS_FRAG_SIZE`. It depends on the Linux sysctl API and the initial network namespace.

## Integration Points
Connection setup and ring allocation use max send/receive WR tunables. `ib_send.c` uses `rds_ib_sysctl_max_unsig_wrs` to decide when to request signaled completions. `ib_recv.c` sets and enforces `rds_ib_sysctl_max_recv_allocation`.

## Risks
The `flow_control` sysctl is explicitly documented as doing nothing for current protocol compatibility, so users may misread it as an active runtime control. Large WR values may pass sysctl validation but fail later during CQ/QP creation. Unbounded receive-allocation values can materially affect memory pressure.

## Test/Build Signals
Build signal is successful sysctl registration with proc handlers available. Runtime checks include reading and writing `/proc/sys/net/rds/ib/*`, observing receive allocation limits in `ib_recv.c`, and verifying module unload unregisters without stale sysctl entries.
