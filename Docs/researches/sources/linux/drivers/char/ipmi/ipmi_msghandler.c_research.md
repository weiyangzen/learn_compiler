# Research: sources/linux/drivers/char/ipmi/ipmi_msghandler.c

## Purpose
This file is the core IPMI message-routing layer above transport-specific SMIs. It owns interface registration, per-user lifecycle, outbound request formatting, inbound response demultiplexing, timeout and retry handling, event distribution, panic-time delivery, and watcher notifications for IPMI clients such as poweroff, watchdog, and userspace-facing adapters.

## Important APIs and Data Structures
- `struct ipmi_smi`: central per-interface object managed here; tracks users, sequence table, transmit queues, pending receive queues, event waiters, maintenance mode, stats, BMC registration state, and lower-layer handler callbacks.
- `struct ipmi_user`: upper-layer registration unit with callback table `struct ipmi_user_hndl`, per-user message count, and event subscription state.
- `struct seq_table`: maps outstanding IPMB/LAN requests to retries, timeouts, sequence IDs, and saved `ipmi_recv_msg` state for retransmission or timeout completion.
- `struct cmd_rcvr`: RCU-protected registry for command consumers interested in unsolicited commands by `(netfn, cmd, channel mask)`.
- `ipmi_create_user()`, `ipmi_destroy_user()`: exported user lifecycle entry points.
- `ipmi_request_settime()`, `ipmi_request_supply_msgs()`, internal `i_ipmi_request()`: request submission path for system-interface, IPMB, IPMB-direct, and LAN messages.
- `ipmi_add_smi()`, `ipmi_unregister_smi()`: exported lower-layer registration and teardown.
- `ipmi_smi_msg_received()`, `ipmi_smi_watchdog_pretimeout()`, `ipmi_poll_interface()`, `ipmi_panic_request_and_wait()`: callbacks/services used by SMI drivers and panic-time clients.

## Control Flow
- Initialization starts in `ipmi_init_msghandler()`, which registers the core driver, starts the global timer/work items, and installs the panic notifier.
- A transport driver calls `ipmi_add_smi()`, which allocates `ipmi_smi`, initializes queues/locks, invokes lower-layer `start_processing`, probes device ID/channel data, creates sysfs attributes, assigns an interface number, and notifies registered `ipmi_smi_watcher`s.
- Clients register through `ipmi_create_user()`. The user is linked onto the interface, refcounted, and can optionally enable watchdog pretimeout watching or event delivery.
- Outbound requests flow through `ipmi_request_settime()`/`ipmi_request_supply_msgs()` into `i_ipmi_request()`. That code validates addressing, allocates/supplies message buffers, formats the payload according to address type, and sends it via `smi_send()`.
- Local SMI requests use `i_ipmi_req_sysintf()`. Remote IPMB/LAN requests use `i_ipmi_req_ipmb()` or `i_ipmi_req_lan()`, which allocate sequence-table entries and snapshot the encoded packet for retry. Direct IPMB requests use `i_ipmi_req_ipmb_direct()`.
- Lower layers return raw completions through `ipmi_smi_msg_received()`, which queues the message and schedules `smi_work()`. `smi_work()` advances the transmit queue, drains pending receives with `handle_new_recv_msgs()`, delivers watchdog pretimeouts, and invokes user receive callbacks.
- `handle_one_recv_msg()` classifies each incoming message and dispatches to specialized decoders for SMI responses, IPMB/LAN response wrappers, unsolicited commands, OEM messages, and event-buffer reads.
- The periodic timer path `ipmi_timeout_work()` scans every interface. `ipmi_timeout_handler()` decrements retry timers, retransmits IPMB/LAN requests when possible, completes exhausted requests with timeout errors, refreshes maintenance mode, and triggers work processing.
- Teardown through `ipmi_unregister_smi()` removes the interface from global lists, prevents new users, shuts down the lower layer, notifies watchers, destroys all users, returns errors for pending traffic, unregisters BMC state, and drops the interface refcount.

## Dependencies
- Linux core facilities: workqueues, timers, refcounting, notifier chains, RCU, mutexes, spinlocks, sysfs device attributes, and module parameters.
- IPMI kernel types and helpers from `<linux/ipmi.h>` and `<linux/ipmi_smi.h>`.
- A lower transport implementation providing `struct ipmi_smi_handlers` methods such as `sender`, `poll`, `request_events`, `start_processing`, and optional maintenance/flush hooks.
- BMC/device helpers such as `ipmi_demangle_device_id()` and the driver model registration path for BMC objects.

## Integration Points
- SMI transport drivers register here through `ipmi_add_smi()` and later call back with `ipmi_smi_msg_received()` and `ipmi_smi_watchdog_pretimeout()`.
- Functional consumers such as `ipmi_poweroff.c` or watchdog code use `ipmi_create_user()`, request APIs, command registration, and event subscription.
- `ipmi_smi_watcher_register()` lets auxiliary modules discover interface arrival/removal without owning transport probing.
- Panic handling integrates with the global kernel panic notifier and can emit SEL/OEM panic breadcrumbs through live interfaces that support polling.

## Risks
- Concurrency is dense: users, command receivers, pending receive queues, and transmit state span mutexes, spinlocks, and RCU. Misordered teardown can leak refs or race with late completions.
- IPMB/LAN retry correctness depends on sequence-table ownership and exact message snapshots; any mismatch can misdeliver responses or spuriously timeout.
- Event delivery can drop events when `waiting_events` exceeds `MAX_EVENTS_IN_QUEUE`, so silent observability loss is possible under prolonged consumer absence.
- Panic-time behavior intentionally bypasses normal allocation and locking assumptions; if a lower layer lacks reliable `poll`/`flush_messages`, panic event logging may stall or partially complete.
- Maintenance mode state changes alter retry timing and event polling; bugs here can suppress normal traffic after firmware update or reset paths.

## Test/Build Signals
- Build signals: exported symbols and module metadata show this file is a foundational kernel object consumed by multiple IPMI modules; it must compile with notifier, workqueue, sysfs, and IPMI core support.
- Runtime signals include sysfs attributes created per interface (`nr_users`, `nr_msgs`, `maintenance_mode`) and debug/dev warnings for malformed packets, queue overflow, retry exhaustion, and BMC registration failure.
- Useful behavioral checks would cover user create/destroy, system-interface requests, IPMB/LAN retries and timeout conversion, event subscription queuing, watcher callbacks, and interface unregister while requests are outstanding.
