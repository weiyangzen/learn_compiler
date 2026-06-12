# Research: sources/linux/drivers/rtc/rtc-optee.c

## Purpose
This driver exposes an RTC implemented by an OP-TEE pseudo trusted application. It supports time, optional offset correction, optional alarms, optional wake alarms, and asynchronous alarm events via a kernel thread.

## Important APIs/Data Structures
- `enum rtc_optee_pta_cmd` defines the OP-TEE command ABI for info, time, offset, alarm, wait, cancel, and wake-status operations.
- `struct optee_rtc_time`, `struct optee_rtc_alarm`, and `struct optee_rtc_info` define shared-memory protocol payloads.
- `struct optee_rtc` stores TEE context, primary and alarm-wait sessions, shared memory, features, alarm thread, and RTC device.
- `optee_rtc_ops` exposes time, offset, alarm, and alarm IRQ enable operations, with feature checks inside each operation.

## Control Flow
Probe allocates the RTC and private state, opens an OP-TEE context, opens a primary session to the RTC PTA, allocates shared memory large enough for the info structure, reads feature and range info, optionally creates an alarm-wait thread and second session for parallel wait calls, enables wakeup if advertised, registers the RTC, clears unsupported RTC feature bits, and starts the alarm thread. Time and alarm operations marshal structures through shared memory and invoke PTA commands. Offset uses value parameters. The alarm thread loops on `PTA_CMD_RTC_WAIT_ALARM`, reporting `RTC_AF` on alarm events and tolerating cancellation status. Remove cancels the wait, stops the thread, closes sessions, frees shared memory, and closes the context.

## Dependencies
The driver depends on the TEE client bus, OP-TEE implementation matching, shared-memory APIs, kernel threads, RTC core APIs, and a fixed TEE client UUID.

## Integration Points
The RTC range and feature bits come from the trusted application. Suspend sends wakeup status to the PTA. Alarm support uses a second TEE session because the primary session may be used for normal RTC calls while the wait command blocks.

## Risks
Correctness depends on a stable TA ABI and accurate `optee_rtc_info.version`. Shared memory is reused for multiple command payloads, relying on RTC framework serialization and command sequencing. Error paths are complex because they must close sessions, stop threads, and free shared memory in order. Month values are passed through directly from OP-TEE structures, so ABI expectations must match Linux `rtc_time` conventions.

## Test/Build Signals
Build with TEE, OP-TEE, kthread, and RTC support. Runtime tests should cover probe with unsupported feature combinations, range import, time set/read, offset support and `-EOPNOTSUPP`, alarm thread event delivery, removal while waiting, and suspend wake-status propagation.
