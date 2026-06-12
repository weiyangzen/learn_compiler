# Research: sources/linux/drivers/platform/x86/intel/speed_select_if/isst_if_mbox_msr.c

## Purpose
Implements the MSR-backed Speed Select mailbox transport for platforms where SST commands are sent through `MSR_OS_MAILBOX_INTERFACE` and `MSR_OS_MAILBOX_DATA`.

## Important APIs/Data Structures
`isst_if_send_mbox_cmd()` formats mailbox interface/data MSRs and polls the busy bit. `struct msrl_action` packages MSR update operations for `smp_call_function_single()`. A registered `isst_if_cmd_cb` dispatches `struct isst_if_mbox_cmd` requests through `isst_if_mbox_proc_cmd()`.

## Control Flow
Command handling validates mailbox command/subcommand via common helpers, writes request data and command MSR on the target CPU, polls busy with retry delays, reads response data for read commands, and stores set commands for resume. PM notifications replay saved commands after hibernation restore. Module init checks CPU ids, registers the mailbox callback, and registers a PM notifier.

## Dependencies
Uses x86 CPU matching, MSR helpers, SMP cross-call execution on the target CPU, PM notifier callbacks, delay helpers, and the SST common character-device registration API.

## Integration Points
Registers as `ISST_IF_DEV_MBOX` with the common `/dev/isst_interface` layer. Shares command validation and resume storage with `isst_if_common.c`.

## Risks
Mailbox operations run on requested CPUs, so offline CPU handling and CPU id mapping are important. Busy polling is bounded by `OS_MAILBOX_RETRY_COUNT`; long firmware latencies surface as `-EBUSY` or command failure. Resume replay must avoid recursively storing commands.

## Test/Build Signals
Build requires the common SST header and x86 MSR support. Runtime signals include callback registration success, mailbox ioctl responses, PM restore replay, and errors when the mailbox busy bit does not clear.
