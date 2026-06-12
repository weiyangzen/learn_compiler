# Research: sources/linux/include/net/bluetooth/hci_core.h

## Purpose

This header defines the Bluetooth HCI core object model and most internal core APIs. It binds controller state, discovery state, connection state, security keys, advertising instances, monitor state, command queues, management hooks, protocol callbacks, and transport driver callbacks into the runtime contract used by Bluetooth core and upper protocols.

## Important APIs/Data Structures

`struct hci_dev` is the central controller object, containing identity addresses, feature/command caches, controller defaults, scan/advertising parameters, workqueues, command queues, request state, discovery state, suspend state, connection hash, key lists, advertising instances, monitor state, coredump state, device object, rfkill, optional extension state, and driver callbacks. `struct hci_conn` tracks per-link state for ACL, LE, SCO/eSCO, CIS, BIS, and PA links, including addresses, handle, security, PHY, ISO QoS, queues, timers, callbacks, and protocol data. Other key structs include inquiry/discovery entries, address lists, key records, advertising monitors, `hci_conn_params`, `hci_chan`, and `hci_cb`.

## Control Flow

Controllers are allocated, registered, opened, closed, reset, suspended, resumed, and unregistered through HCI core APIs. Received frames enter `hci_recv_frame` or diagnostic paths; command queues and workqueues serialize outbound commands. Discovery uses inquiry cache lists and discovery state transitions. Connections are inserted into `conn_hash`, counted by link type, looked up under RCU, held/dropped through reference and hold counters, and reported to upper protocols through callback lists. Management notifications mirror power, pairing, discovery, advertising, and connection events to control sockets.

## Dependencies

The header includes HCI wire definitions, driver-command definitions, sync command declarations, HCI socket definitions, coredump support, IDR/IDA, LEDs, RCU/SRCU, spinlocks, mutexes, workqueues, rfkill, debugfs, devices, skbuff queues, and optional extension configuration.

## Integration Points

Transport drivers fill the function pointers in `hci_dev` and may attach private data. L2CAP, SCO, and ISO integrate through connect/disconnect/data indications and protocol callbacks. Management sockets use the mgmt notification functions and handler registration. HCI sockets and monitors receive copies of HCI traffic. Sysfs/debugfs/rfkill/device core expose controller and connection lifecycle externally.

## Risks

This header encodes many concurrency contracts: `hdev->lock`, request locks, RCU connection hash traversal, callback-list mutexes, delayed work lifetimes, and refcount versus hold-count distinctions. Inline lookup helpers return objects found under RCU, so callers must understand lifetime rules. Feature/quirk capability macros directly gate command selection; incorrect bits can send unsupported commands. Connection parameter validation is strict and logs warnings for invalid values.

## Test/Build Signals

Build signals include Bluetooth core with LE, BR/EDR, ISO, devcoredump, LED, MSFT, and AOSP extension configurations. Runtime signals include controller registration/open/close, command timeout handling, discovery, advertising, LE connection parameter validation, key management, connection hash accounting, suspend/resume, management event emission, and HCI traffic fanout to sockets/monitors.
