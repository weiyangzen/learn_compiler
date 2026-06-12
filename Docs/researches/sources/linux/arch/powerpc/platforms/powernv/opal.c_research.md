# Research: sources/linux/arch/powerpc/platforms/powernv/opal.c

## Purpose
`opal.c` is the central PowerNV OPAL integration layer. It discovers firmware entry points, initializes OPAL-backed subsystems, routes firmware messages, provides console I/O helpers, manages the OPAL poller thread, exports firmware memory through sysfs, and handles major machine-check/HMI recovery paths.

## Important APIs/Data Structures
- `struct opal`: global runtime descriptor with firmware base, entry, and size discovered from the flat DT.
- `opal_node`, `opal_kobj`: global anchors for DT traversal and `/sys/firmware/opal`.
- `struct atomic_notifier_head opal_msg_notifier_head[OPAL_MSG_TYPE_MAX]`: typed firmware message fanout.
- Replay queue types `struct opal_msg_node`, `msg_list`, and `msg_list_size`: preserve early messages until notifiers register.
- Console helpers: `opal_get_chars()`, `opal_put_chars()`, `opal_put_chars_atomic()`, `opal_flush_console()`, `opal_flush_chars()`.
- Error/recovery helpers: `opal_machine_check()`, `opal_handle_hmi_exception()`, `pnv_platform_error_reboot()`, `opal_mce_check_early_recovery()`.
- Scatter-gather and errno helpers: `opal_vmalloc_to_sg_list()`, `opal_free_sg_list()`, `opal_error_code()`.

## Control Flow
- Early boot:
- `early_init_dt_scan_opal()` discovers firmware addresses and enables `FW_FEATURE_OPAL`.
- `early_init_dt_scan_recoverable_ranges()` loads machine-check recovery fixup ranges.
- `opal_register_exception_handlers()` installs legacy firmware exception hooks when needed.
- Main init:
- `opal_init()` runs at `machine_subsys_initcall`, locates `/ibm,opal`, creates console devices, initializes message IRQ delivery, async completions, sensors, HMI support, optional platform devices, heartbeat poller, IMC devices, message-log support, sysfs, dump regions, powercap/PSR/sensor-group/power-control/secure-variable support, and several other OPAL-backed platform devices.
- Messaging:
- `opal_message_init()` allocates the inbound message buffer, initializes notifier heads, maps the `OPAL_EVENT_MSG_PENDING` virq, and requests its interrupt.
- `opal_handle_message()` pulls one message with `opal_get_msg()` and dispatches it through `opal_message_do_notify()`, replaying queued messages for late listeners.
- Polling:
- `kopald()` loops, calling `opal_handle_events()` and sleeping based on `opal_heartbeat` unless pending events force immediate work.
- Shutdown:
- `opal_shutdown()` disables OPAL interrupts, synchronizes reboot state with firmware, and unregisters the dump region.

## Dependencies
- Broad Linux core infrastructure: OF, interrupts, kthreads, sysfs, notifier chains, memblock, console, kmsg dump.
- OPAL firmware entry/async/messaging APIs plus many subsystem-specific helpers.
- Other PowerNV files in this directory: irqchip, msglog, kmsg, sysparam, sensor, powercap, PSR, power control, IMC, and secure variables.

## Integration Points
- This file is the hub for nearly every OPAL-backed PowerNV subsystem.
- Many sibling files depend on exported helpers such as `opal_message_notifier_register()`, `opal_flush_console()`, `opal_error_code()`, and `opal_wake_poller()`.
- Exports sysfs firmware data under `/sys/firmware/opal`, including DT-described memory exports and the message log.
- Exports many OPAL symbols to other kernel subsystems and modules.

## Risks
- It mixes early boot discovery, runtime service dispatch, and fatal-error handling in one large compilation unit, so regressions can have wide impact.
- Firmware messages are queued only up to `OPAL_MSG_QUEUE_MAX`; early bursts before notifier registration can overflow.
- Several sysfs export paths expose raw reserved memory directly via `__va()` mappings and DT-described sizes.
- Fatal error handling intentionally escalates to platform reboot/panic and depends on correct firmware semantics.

## Test/Build Signals
- Built into the PowerNV machine init path via `machine_early_initcall` and `machine_subsys_initcall`.
- Runtime signals include successful OPAL feature detection, creation of `/sys/firmware/opal`, working message IRQ registration, and functioning heartbeat poller when `ibm,heartbeat-ms` is present.
