# Research: sources/linux/arch/sparc/kernel/ds.c

## Purpose
Implements the SPARC Logical Domains domain-services (`ds`) driver. It binds a VIO/LDC channel, negotiates the DS protocol, registers service capabilities such as `md-update`, `domain-shutdown`, `domain-panic`, `dr-cpu`, and variable configuration, and dispatches asynchronous service messages into kernel actions.

## Important APIs/Data Structures
- `struct ds_msg_tag`, `struct ds_*` request/ack payloads define the wire protocol framing and message kinds.
- `struct ds_cap_state` models one advertised service, its callback, negotiated handle, and registration state.
- `struct ds_info` owns one LDC channel, handshake state, receive buffer, and the per-channel capability array.
- Public entry points include `ldom_set_var()`, `ldom_reboot()`, and `ldom_power_off()`.
- Key helpers are `__ds_send()/ds_send()`, `find_cap()`, `register_services()`, and `ds_handshake()`.

## Control Flow
- `ds_init()` optionally probes reboot-data HV support, starts the `kldomd` worker thread, and registers the VIO driver.
- `ds_probe()` allocates `ds_info`, clones the capability template, allocates/binds the LDC channel, and links the instance into `ds_info_list`.
- `ds_event()` handles LDC state changes: `LDC_EVENT_UP` triggers `ds_up()` and the `DS_INIT_REQ`, `LDC_EVENT_RESET` clears negotiated state, and `LDC_EVENT_DATA_READY` drains packets.
- Handshake packets flow through `ds_handshake()`, which transitions `DS_HS_START -> DS_HS_DONE` and sends `DS_REG_REQ` messages for each service.
- Data packets are copied into `ds_work_list` by `ds_data()` and later processed by `ds_thread()`/`process_ds_work()`, which resolve the service handle and invoke the service callback.
- Service callbacks either acknowledge the request and trigger side effects (`mdesc_update()`, `orderly_poweroff()`, `panic()`, CPU hotplug) or complete a synchronous wait path (`ds_var_data()` for `ldom_set_var()`).

## Dependencies
- Uses LDC/VIO interfaces from `<asm/ldc.h>` and `<asm/vio.h>`.
- Depends on machine-description helpers (`mdesc_update()`, `mdesc_populate_present_mask()`, `mdesc_fill_in_cpu_data()`), CPU hotplug (`add_cpu()`, `remove_cpu()`), and hypervisor calls such as `sun4v_reboot_data_set()`.
- Includes local integration through `kernel.h` and `asm/irq.h` for `fixup_irqs()`.

## Integration Points
- Consumes VIO device nodes of type `"domain-services-port"`.
- Bridges platform management events into generic kernel mechanisms: shutdown, panic, CPU online/offline, and firmware variable updates.
- Reboot handling chooses between the HV reboot-data API and the DS `var-config` service based on `reboot_data_supported`.

## Risks
- Handshake and send paths are lock-sensitive; `ds_event()` holds `ds_lock` while reading packets, while variable updates spin on a doorbell with polling and fixed timeout.
- Unknown or mismatched handles trigger NACKs, so stale capability state after reset would break service delivery.
- `dr-cpu` actions directly affect CPU topology and rely on later `fixup_irqs()` redistribution.
- `ds_conn_reset()` only logs, so recovery is limited to state clearing and later reconnect events.

## Test/Build Signals
- Build signals include `CONFIG_HOTPLUG_CPU` gating the `dr-cpu` protocol and `fs_initcall(ds_init)` wiring.
- Runtime success is visible through kernel logs such as service registration messages, machine-description update notices, and reboot-data capability detection.
- Failures surface as `REG NACK`, LDC reset logs, variable-set errors, or CPU startup/shutdown error prints.
