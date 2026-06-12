# Research: sources/linux/net/bluetooth/hci_sync.c

## Purpose

`hci_sync.c` is the synchronous command orchestration layer for the Linux Bluetooth HCI core. It converts HCI command submission, controller initialization, power transitions, advertising, scanning, discovery, suspend/resume, and connection procedures into serialized command sequences that wait for command-complete/status or a selected event before returning.

The file is also a central policy bridge between management state and controller state: it updates EIR/class/name, LE advertising data, accept and resolving lists, privacy addresses, discovery scans, connection setup, isochronous procedures, and controller feature masks.

## Important APIs and Data Structures

- `hci_cmd_sync_alloc()`, `__hci_cmd_sync_sk()`, `__hci_cmd_sync()`, `hci_cmd_sync()`, `__hci_cmd_sync_status_sk()`, and `hci_cmd_sync_status()` allocate HCI command skbs, queue them, wait on `hdev->req_wait_q`, and translate controller status into Linux errors.
- `hci_cmd_sync_submit()`, `hci_cmd_sync_queue()`, `hci_cmd_sync_queue_once()`, `hci_cmd_sync_run()`, `hci_cmd_sync_dequeue*()`, and `hci_cmd_sync_cancel*()` manage deferred synchronous command work in `hdev->cmd_sync_work_list`.
- `struct hci_request` is used locally to assemble a queue of command skbs for synchronous execution.
- `struct hci_cmd_sync_work_entry` entries carry a callback, opaque data, and optional destroy callback for serialized workqueue execution.
- `struct hci_dev` is the main state carrier: flags, queues, workqueues, command counters, advertising instances, discovery state, accept/resolving lists, connection hashes, privacy addresses, and transport callbacks are all read or mutated here.
- Advertising paths use `struct adv_info`, advertising instance lists, `hci_update_adv_data_sync()`, `hci_setup_ext_adv_instance_sync()`, `hci_enable_advertising_sync()`, `hci_remove_advertising_sync()`, and periodic advertising helpers.
- Scan/discovery paths use `hci_update_passive_scan_sync()`, `hci_start_discovery_sync()`, `hci_stop_discovery_sync()`, accept list helpers, and interleaved scan delayed work.
- Lifecycle paths include `hci_dev_open_sync()`, `hci_dev_close_sync()`, `hci_set_powered_sync()`, `hci_suspend_sync()`, and `hci_resume_sync()`.

## Control Flow

The basic synchronous command path builds an skb with the HCI command header, marks the first and last request skbs, splices the request queue into `hdev->cmd_q`, wakes `hdev->cmd_work`, and waits until completion, cancellation, interrupt, or timeout. `hci_cmd_sync_complete()` records the result, optionally preserves the response skb, frees the request skb, and wakes waiters.

Deferred command work is serialized by `hci_cmd_sync_work()`. It removes one entry at a time from `hdev->cmd_sync_work_list`, takes the request-sync lock, invokes the callback, invokes the destroy hook with the result, and frees the entry. Queue-once helpers avoid duplicate callback/data/destroy tuples.

Controller initialization runs staged command tables. Setup handles transport quirks, invalid or firmware-provided addresses, and unconfigured devices. Init stages read version, address, features, command masks, buffer sizes, LE state, event masks, codec support, and optional features. Power-on calls open, init, state publication, and powered updates; power-off clears advertising, stops discovery, disconnects connections, and closes.

Advertising control chooses between legacy and extended advertising, decides privacy address type, sets advertising parameters, data, scan response data, periodic advertising data, and enable state. Instance timeouts are driven by delayed work and may rotate legacy advertising instances in software.

Scanning and discovery disable existing scans before parameter changes, update random addresses and accept/resolving lists, choose duplicate filtering and filter policies, then enable passive or active scanning. Interleaved discovery alternates LE active scanning and BR/EDR inquiry depending on discovery type and quirks.

Connection helpers queue ACL, LE, CIS, PA, BIG, PAST, PHY, and packet-type operations. Many use event-specific waits so command completion does not race connection state cleanup.

## Dependencies

- Kernel networking and skb infrastructure, workqueues, delayed work, wait queues, mutexes, atomics, timers, RCU lists, and Bluetooth address helpers.
- Bluetooth HCI core definitions from `hci_core.h`, management APIs from `mgmt.h`, SMP privacy/RPA helpers from `smp.h`, EIR builders from `eir.h`, debugfs helpers, codec helpers, vendor extension hooks (`msft.h`, `aosp.h`), and LED updates.
- Controller capability macros and command parameter/response structs for BR/EDR, LE, extended advertising, periodic advertising, ISO/CIS/BIS, PAST, privacy, and channel sounding.
- Transport callbacks on `struct hci_dev`, including `open`, `close`, `setup`, `post_init`, `shutdown`, `flush`, `set_bdaddr`, and `set_diag`.

## Integration Points

- Exports the command-sync API used by other Bluetooth subsystems to submit HCI commands without hand-managing command queues.
- Bridges mgmt state changes to controller commands for power, discoverable/connectable state, advertising, scanning, and device registration events.
- Integrates with `hci_core` command work through `hdev->cmd_q`, `hdev->cmd_work`, `hdev->sent_cmd`, and completion callbacks stored in skb control blocks.
- Coordinates with connection management by updating `hci_conn` states, pending LE action lists, connection timeouts, and cleanup callbacks.
- Publishes state changes through `hci_sock_dev_event()`, `mgmt_index_added()`, `mgmt_power_on()`, `mgmt_advertising_removed()`, and power LEDs.
- Uses vendor extension hooks to open/close or suspend/resume Microsoft and Android-specific controller support.

## Risks

- The request path relies on exact locking and wakeup ordering around `hdev->req_status`, `req_lock`, wait queues, and skb ownership. Mistakes can deadlock, leak skbs, or return stale responses.
- Workqueue cancellation and unregister paths must not leave queued callbacks holding freed data; destroy hooks are essential for queued entries with allocated payloads.
- Advertising and scanning are deeply coupled with privacy and resolving-list state. Controllers can reject commands if scanning, advertising, or initiating is active when lists or random addresses are changed.
- Legacy and extended advertising paths have different controller semantics. Sharing instance `0x00` with directed advertising and general advertising is especially sensitive.
- Suspend/resume changes event masks, filters, scanning, advertising, and connections. Reordering can break wake-on-Bluetooth behavior or wake the host unexpectedly.
- Many controller quirks intentionally skip advertised features. Removing these checks can regress known hardware.
- Event-specific waits must match the actual event the controller will emit; waiting on a command-status path when state cleanup depends on a later event can race connection teardown.

## Test and Build Signals

- Compile coverage should include Bluetooth HCI core with BR/EDR, LE, extended advertising, privacy, ISO, and vendor extension configurations enabled.
- Useful runtime signals are successful adapter power on/off, init without command timeout logs, mgmt index-added/power events, stable discovery start/stop, passive scanning during background connections, and advertising instance add/remove/timeout behavior.
- Regression tests should exercise both legacy and extended advertising controllers, privacy enabled and disabled, rfkill, invalid BD_ADDR setup, user-channel mode, suspend/resume wake configuration, ACL and LE connection cancellation, and ISO PA/BIG/CIS procedures.
- Kernel logs reporting `Opcode ... failed`, scan disable failures, accept/resolving list failures, or command-sync timeouts indicate high-value failure points.
