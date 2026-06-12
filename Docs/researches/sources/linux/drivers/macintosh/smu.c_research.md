# Research: sources/linux/drivers/macintosh/smu.c

## Purpose
`smu.c` is the PowerMac G5 System Management Unit driver. It queues SMU commands through a low-memory command buffer and doorbell GPIO, supports RTC, shutdown/restart, SMU-mediated I2C transfers, SDB partition extraction, sysfs child exposure, and a `/dev/smu` misc interface.

## Important APIs/Data Structures
- `struct smu_device` holds doorbell/message GPIO nodes/IRQs, command buffer, command queues, current command, I2C queue state, and retry timer.
- `struct smu_cmd_buf` is the hardware-visible command buffer.
- Exported APIs include `smu_queue_cmd()`, `smu_queue_simple()`, `smu_poll()`, `smu_done_complete()`, `smu_spinwait_cmd()`, `smu_present()`, `smu_get_ofdev()`, and `smu_get_sdb_partition()`.
- `struct smu_private` tracks `/dev/smu` file state, one pending user command, wait queue, and buffer.

## Control Flow
Early `smu_init()` finds the `smu` node, allocates a low-2GB command buffer, locates the doorbell/message GPIOs, maps the doorbell buffer pointer, and marks the system controller as SMU. `core_initcall` maps/requests IRQs and sets up the I2C retry timer. Command enqueue appends to `cmd_list`; `smu_start_cmd()` copies data into the buffer, flushes cache, optionally disables nap, writes the buffer physical address, and rings the doorbell. The doorbell IRQ validates completion, reads replies, updates command status, starts the next command, and invokes completion callbacks outside ownership-sensitive fields. I2C commands are serialized through a separate queue and may retry via timer. `/dev/smu` accepts command headers, queues commands, and read/poll returns replies.

## Dependencies
The driver depends on OF, platform devices, IRQs, GPIO feature calls, memblock allocation, cache flushing, miscdevice, poll/wait queues, RTC types, and SMU command structures from `asm/smu.h`.

## Integration Points
It sets `sys_ctrler = SYS_CTRLER_SMU`, exposes an OF platform device for `smu` and `smu-sensors` children, provides `/dev/smu`, supplies RTC/power callbacks to architecture code, and supports other drivers through exported command/I2C/SDB APIs.

## Risks
The hardware protocol has no general command timeout. Several comments note unknown SMU event semantics and hard-coded doorbell buffer address. The I2C completion path appears delicate and list manipulation must preserve current/pending command ordering. User command mode supports events syntactically but event reads are unimplemented.

## Test/Build Signals
Build requires PowerMac SMU headers and OF platform support. Runtime signals include `SMU: Driver 0.7`, successful IRQ mapping, `/dev/smu`, platform `smu-sensors` creation, working `smu_get_rtc_time()`/`smu_set_rtc_time()`, successful SDB partition extraction, and I2C client drivers functioning through SMU transfers.
