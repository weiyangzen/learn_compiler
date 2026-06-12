# Research: sources/linux/drivers/scsi/isci/port.c

## Purpose

`port.c` implements the ISCI logical port runtime for the Intel SCU SAS/SATA driver. It owns port state transitions, phy membership, libsas link notifications, dummy scheduler workaround resources, hard reset handling, port task scheduler control, VIIT programming, and per-port request accounting.

## Important APIs/Data Structures

- Public entry points include `sci_port_construct`, `sci_port_start`, `sci_port_stop`, `sci_port_add_phy`, `sci_port_remove_phy`, `sci_port_link_up`, `sci_port_link_down`, `sci_port_start_io`, `sci_port_complete_io`, `sci_port_get_properties`, `sci_port_get_sas_address`, `sci_port_get_attached_sas_address`, `sci_port_get_max_allowed_speed`, `sci_port_broadcast_change_received`, `isci_port_perform_hard_reset`, `isci_ata_check_ready`, `isci_port_formed`, and `isci_port_deformed`.
- `struct isci_port` is defined in `port.h`; this file mutates its state machine, phy masks, `reserved_rni`, `reserved_tag`, request counters, hang-detection users, and memory-mapped scheduler/VIIT register pointers.
- `sci_port_state_table` binds `SCI_PORT_*` states to enter/exit handlers. Ready is split into waiting, operational, and configuring substates.
- Dummy RNC and dummy task helpers (`sci_port_construct_dummy_rnc`, `sci_port_construct_dummy_task`, `sci_port_post_dummy_remote_node`, `sci_port_post_dummy_request`) reserve hardware resources to work around scheduler behavior.
- Hardware access is concentrated through `readl`, `writel`, `sci_controller_post_request`, port task scheduler registers, link-layer registers, and VIIT entries from `registers.h`.

## Control Flow

- Construction initializes the base state machine at `SCI_PORT_STOPPED`, marks the logical index as dummy, clears masks/counters, initializes the timer, and clears the phy table.
- `sci_port_start` is legal only from stopped state. It refuses ports with assigned devices, allocates dummy RNC/task resources, validates the current phy mask against hardware-supported combinations, and moves to `SCI_PORT_READY`, whose enter handler posts a dummy RNC and then enters waiting.
- Link-up transitions activate phys, notify libsas when requested, resume phys for SAS, verify wide-port attached SAS address consistency, and move a waiting port into operational. Link-down deactivates the phy, optionally notifies libsas, and returns the port to waiting if no active phys remain.
- Operational entry programs port-to-phy mapping registers, resumes newly active phys, updates the VIIT entry, and posts a dummy request. Operational exit aborts the dummy request and invalidates the dummy RNC when leaving the broader ready state.
- `sci_port_start_io` accepts I/O only in operational state and increments `started_request_count`; `sci_port_complete_io` decrements and completes stopping/configuring transitions when counts reach zero.
- Hard reset selects an active phy, calls `sci_phy_reset`, arms a timer, marks the port not ready, and enters resetting. Timeout moves to failed; successful return to ready calls the reset completion path and wakes the host event queue.

## Dependencies

- `port.h` supplies the exported interface, `struct isci_port`, state enum, flags, and inline request-count helper.
- `remote_device.h` is indirectly required for device flags touched during link-down handling.
- `registers.h` supplies VIIT and port task scheduler bit definitions and register layouts used by the `readl`/`writel` paths.
- The file depends on kernel/libsas concepts such as `asd_sas_phy`, `domain_device`, `sas_notify_port_event`, `sas_notify_phy_event`, `sas_phy_disconnected`, timers, wait queues, and spinlocks.
- It calls phy/controller/request helpers declared outside this file set; within this subset, those calls form integration boundaries rather than locally implemented behavior.

## Integration Points

- `port_config.c` drives `sci_port_add_phy`, `sci_port_remove_phy`, `sci_port_link_up`, and `sci_port_link_down` after manual or automatic port-configuration decisions.
- `remote_device.c` relies on `sci_port_start_io`, `sci_port_complete_io`, `sci_port_get_properties`, and `sci_port_get_max_allowed_speed` when constructing devices and running requests.
- `port.h` exposes libsas callbacks `isci_port_formed` and `isci_port_deformed`, which map libsas ports back to `struct isci_port`.
- `registers.h` is the contract for the memory-mapped scheduler, link-layer, and VIIT writes performed here.

## Risks

- State-machine correctness is sensitive: many public operations return `SCI_FAILURE_INVALID_STATE`, and missed transitions can strand dummy resources, request counts, or waiters.
- Request count underflow is only guarded by `WARN_ONCE`; mismatched start/complete paths can still leave hardware teardown waiting forever or allow premature teardown.
- Wide-port validation depends on matching attached SAS addresses and max speed generations. Incorrect phy assignment can create unsupported hardware configurations.
- The dummy RNC/task workaround uses ordered MMIO writes, read flushes, and delays. Reordering or removing these operations risks scheduler starvation or hardware races.
- Link-down during hard reset is intentionally intercepted; errors in `last_active_phy` or reset completion can produce missing libsas removal notifications.
- Direct-attached SATA handling has special SAS address synthesis and disallows wide SATA ports, making SATA link events a high-risk area.

## Test/Build Signals

- Compile coverage should include this file with `port.h`, `remote_device.h`, and `registers.h` because it uses shared enums, flags, and register layouts.
- Runtime signals are kernel logs from wrong-state warnings, invalid-link warnings, hard-reset failures, and port ready/not-ready debug messages.
- Behavioral validation should exercise start/stop, manual and automatic phy add/remove, wide-port formation, SATA narrow-port handling, broadcast change notification, hard reset success/failure, and I/O start/complete accounting.
- No standalone tests are present in this file; confidence primarily comes from kernel build, libsas discovery/removal paths, and hardware or emulation tests that drive link events and SCU completions.
