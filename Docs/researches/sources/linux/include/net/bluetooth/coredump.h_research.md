# Research: sources/linux/include/net/bluetooth/coredump.h

## Purpose

This header defines optional Bluetooth HCI device coredump support. It gives drivers a way to register firmware dump callbacks, accumulate dump data, timeout collection, and report completion or abort through devcoredump infrastructure.

## Important APIs/Data Structures

`struct hci_devcoredump` stores support state, collection state enum, timeout, buffer pointers, dump skb queue, work items, and driver callbacks. Callback types are `coredump_t`, `dmp_hdr_t`, and `notify_change_t`. When `CONFIG_DEV_COREDUMP` is enabled, APIs include reset, RX work, timeout work, register, init, append skb, append pattern, complete, and abort. Disabled builds provide inline stubs returning `-EOPNOTSUPP` for operational calls.

## Control Flow

A driver registers callbacks and initializes dump storage. Dump data is appended as skbs or generated patterns and processed by `dump_rx` work. A delayed timeout transitions stale collections. Completion publishes the collected dump, while abort tears it down. State moves among idle, active, done, abort, and timeout.

## Dependencies

The header relies on `struct hci_dev`, `struct sk_buff`, skb queues, workqueues, delayed work, and the kernel devcoredump configuration. It is included by HCI core state through `struct hci_dev`.

## Integration Points

HCI core initializes the devcoredump work in `hci_devcd_setup`. HCI transport drivers use the registration and append APIs to expose firmware dump data. The implementation integrates with device coredump support when available and degrades to unsupported stubs otherwise.

## Risks

Buffer pointer accounting (`head`, `tail`, `end`) must prevent overflow. Timeout and RX work can race with driver callbacks if state transitions are not synchronized by implementation code. Disabled configurations return unsupported, so drivers must tolerate that. Dump data can be large, making allocation size and cleanup important.

## Test/Build Signals

Build signals include `CONFIG_DEV_COREDUMP=y` and disabled builds. Runtime signals include driver registration, dump initialization, append operations, timeout handling, completion publication, abort cleanup, and no-op behavior in unsupported builds.
