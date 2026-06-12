# Research: sources/linux/include/net/bluetooth/hci_sync.h

## Purpose

This header declares synchronous and queued HCI command helpers. It provides request state constants, request locking macros, command allocation/execution APIs, work queue entry types, and higher-level synchronous operations for controller setup, advertising, scanning, discovery, power, suspend/resume, connection, ISO, and PHY changes.

## Important APIs/Data Structures

`struct hci_request` groups an HCI device, a command skb queue, and a build error. `struct hci_cmd_sync_work_entry` stores queued work callbacks and optional destroy callbacks. Low-level APIs include `hci_cmd_sync_alloc`, `__hci_cmd_sync`, `hci_cmd_sync`, event-specific sync variants, and status-returning variants. Queue APIs submit, queue, run, lookup, cancel, and dequeue sync work. Higher-level APIs update EIR/class/name, random addresses, advertising data and instances, passive scans, RSSI/tx power, controller reset/open/close, powered state, discoverable/connectable state, inquiry/discovery, suspend/resume, ACL/LE/ISO connection flows, and PHY changes.

## Control Flow

Callers enqueue or run sync work against `hdev->cmd_sync_work_list` and protect request state with `hci_req_sync_lock`. A synchronous command sends an opcode with parameters and waits for command complete/status or a specified event. The header explicitly warns that sync-suffixed functions must not be called with `hdev->lock` held because completion events may need the same lock.

## Dependencies

The header depends on `struct hci_dev`, `struct hci_conn`, `struct hci_conn_params`, `struct adv_info`, skbuffs, sockets, list heads, mutexes in `hci_dev`, and HCI opcode/payload definitions from `hci.h`.

## Integration Points

HCI core initialization, management operations, advertising/scanning logic, connection setup/abort, ISO CIG/BIG/PA procedures, and power/suspend paths call these helpers to serialize controller commands. Socket context can be carried through `_sk` variants.

## Risks

Deadlock risk is explicit if synchronous helpers run while holding `hdev->lock`. Work de-duplication through `queue_once`/`run_once` depends on function/data/destroy identity. Timeouts and cancellation must propagate errors and call destroy callbacks correctly. High-level helpers must respect controller feature/quirk gates defined in `hci.h` and `hci_core.h`.

## Test/Build Signals

Build signals include Bluetooth HCI core with LE/ISO features. Runtime signals include command complete/status matching, timeout/cancel behavior, serialized advertising updates, scan enable/disable, power transitions, discovery start/stop, ACL/LE connect/cancel, CIS/BIG/PA operations, and absence of lockdep warnings around sync calls.
