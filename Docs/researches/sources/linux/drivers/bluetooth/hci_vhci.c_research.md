# Research: sources/linux/drivers/bluetooth/hci_vhci.c
## Purpose
This file provides the virtual HCI (`vhci`) driver that bridges a userspace file descriptor to a kernel `hci_dev`. It is mainly a testing and emulation transport: userspace can create a virtual controller, inject inbound HCI traffic, receive outbound HCI frames, toggle wake/suspend state, and trigger devcoredump flows without real hardware.

## Important APIs/Data Structures
`struct vhci_data` stores the per-open-file state: the optional `hci_dev`, a read queue for frames sent from kernel to userspace, synchronization around delayed auto-open and suspend work, wake/suspend flags, optional Microsoft opcode and AOSP extension flags, and an `initialized` counter used to gate wakeups.

Key HCI callbacks are `vhci_open_dev()`, `vhci_close_dev()`, `vhci_flush()`, `vhci_send_frame()`, `vhci_get_data_path_id()`, `vhci_get_codec_config_data()`, `vhci_wakeup()`, and `vhci_setup()`. The userspace file interface is implemented by `vhci_read()`, `vhci_write()`, `vhci_poll()`, `vhci_open()`, and `vhci_release()`. Debugfs hooks expose `force_suspend`, `force_wakeup`, `msft_opcode`, `aosp_capable`, and `force_devcoredump`.

## Control Flow
Opening `/dev/vhci` allocates `vhci_data`, initializes queues and work items, and schedules `vhci_open_timeout()` to create a default controller after one second if userspace does not explicitly request one first. Userspace can also write an `HCI_VENDOR_PKT` command byte to `vhci_get_user()`, which interprets it as a controller-creation opcode and calls `vhci_create_device()`.

`__vhci_create_device()` allocates and registers an `hci_dev`, sets bus type `HCI_VIRTUAL`, wires the HCI callbacks, applies quirks based on opcode bits, creates debugfs knobs, and pushes an initial vendor packet into the read queue to notify userspace of the newly assigned controller ID.

When the kernel sends frames toward userspace, `vhci_send_frame()` prepends the HCI packet type and enqueues the skb in `readq`. Userspace drains that queue through `vhci_read()`. The reverse direction goes through `vhci_write()` and `vhci_get_user()`, which accept regular HCI EVENT/ACL/SCO/ISO packets for injection into `hci_recv_frame()` or vendor control packets for lifecycle commands.

Closing the file cancels outstanding work, removes debugfs entries, unregisters and frees the HCI device if one exists, purges the queue, and frees `vhci_data`.

## Dependencies
The file depends on the Bluetooth HCI core, miscdevice infrastructure, poll/waitqueue primitives, debugfs, skb helpers, and optional devcoredump support. It also integrates with optional Bluetooth Microsoft and AOSP extension support via `CONFIG_BT_MSFTEXT` and `CONFIG_BT_AOSPEXT`.

## Integration Points
The main integration point is the `/dev/vhci` misc device (`VHCI_MINOR`). Userspace test harnesses or emulators use that file to create and drive virtual controllers. The driver also plugs into the HCI devcoredump framework and exposes debugfs files beneath each registered `hci_dev`.

Within the Bluetooth stack, the registered device advertises `HCI_QUIRK_NON_PERSISTENT_SETUP` and `HCI_QUIRK_SYNC_FLOWCTL_SUPPORTED`, making it behave like a software-defined controller that may be reconfigured per open.

## Risks
The driver trusts userspace packet framing and controller-creation opcodes fairly directly, so malformed or adversarial writes can intentionally produce `-EINVAL`/`-ENODEV` paths or exercise unusual HCI stack behavior. Because the transport is effectively a loop between userspace and kernel queues, mistakes in test harnesses can also deadlock on reads or leave the delayed auto-create path racing with explicit device creation.

Debugfs control knobs mutate suspend/wakeup and extension capability state at runtime, which is useful for testing but can create state combinations that real hardware would never expose.

## Test/Build Signals
Build-time signals are `module_misc_device(vhci_miscdev)` and the module aliases for `vhci`. Runtime signals include successful controller creation packets on the read queue, debugfs files appearing under the HCI device, and userspace being able to inject or observe HCI traffic through `/dev/vhci`. The devcoredump test path offers an explicit diagnostic signal when `force_devcoredump` is written.
