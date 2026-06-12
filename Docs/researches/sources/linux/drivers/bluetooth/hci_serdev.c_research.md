# Research: sources/linux/drivers/bluetooth/hci_serdev.c
## Purpose
This file is the generic serdev-backed HCI UART glue layer. It turns a protocol-specific `struct hci_uart_proto` implementation into a registered `struct hci_dev`, handles serdev open/close and write scheduling, forwards received bytes into the active transport parser, and maintains common HCI accounting.

## Important APIs/Data Structures
The central object is `struct hci_uart`, declared in `hci_uart.h` and passed into every function here. Important callbacks wired into `struct hci_dev` are `hci_uart_open()`, `hci_uart_close()`, `hci_uart_flush()`, `hci_uart_send_frame()`, `hci_uart_setup()`, and the default `hci_uart_wakeup()`. On the serdev side, `hci_serdev_client_ops` exposes `hci_uart_receive_buf()` and `hci_uart_write_wakeup()`.

Internal helpers `hci_uart_tx_complete()`, `hci_uart_dequeue()`, and `hci_uart_write_work()` implement the shared TX engine. Public registration entry points are `hci_uart_register_device_priv()` and `hci_uart_unregister_device()`.

## Control Flow
Driver-specific serdev transports call `hci_uart_register_device_priv()`. That function installs serdev client ops, initializes the protocol rwsem, opens the serdev port, calls the protocol's `open()` method, allocates an HCI device, wires common HCI callbacks, applies quirk bits from `hdev_flags`, and optionally registers the HCI device immediately unless `HCI_UART_INIT_PENDING` is set.

Outbound HCI frames arrive in `hci_uart_send_frame()`, which hands the skb to the protocol's `enqueue()` method and kicks the TX worker via `hci_uart_tx_wakeup()`. `hci_uart_write_work()` then repeatedly dequeues data, writes as much as the serdev layer accepts, keeps partially sent skbs in `hu->tx_skb`, and updates packet counters when a frame fully drains.

Inbound bytes arrive from serdev in `hci_uart_receive_buf()`. If the protocol is ready, the function delegates the raw buffer to `hu->proto->recv()` and increments `byte_rx` statistics. Setup-time speed selection happens in `hci_uart_setup()`, which chooses init and operational baud rates, optionally asks the protocol to switch the controller baud rate, invokes protocol-specific `setup()`, and otherwise falls back to a vendor-detection probe using `HCI_OP_READ_LOCAL_VERSION`.

Teardown through `hci_uart_unregister_device()` cancels init/TX work, unregisters and frees the HCI device if needed, calls the protocol `close()` method, closes serdev if the protocol still owns it, and destroys the rwsem.

## Dependencies
This file depends on the serdev framework, the Bluetooth HCI core, skb utilities, and the protocol contract defined in `hci_uart.h`. It expects protocol implementations to provide queue management and packet parsing while the generic layer owns HCI registration, default statistics, and serdev callback plumbing.

## Integration Points
Every serdev-based Bluetooth UART transport in this subtree, such as Nokia or QCA, integrates through `hci_uart_register_device_priv()` and the `struct hci_uart_proto` callbacks. The file also interacts with protocol-defined speed fields (`init_speed`, `oper_speed`) and quirk flags carried in `hdev_flags`.

Because `hci_uart_setup()` can trigger vendor detection when no protocol setup method exists, this file also forms part of the HCI initialization contract even for simpler transports.

## Risks
This layer assumes protocol `enqueue()`, `dequeue()`, and `recv()` callbacks are internally consistent and safe to call under the generic TX/RX scheduling model. A buggy protocol can therefore corrupt common state or deadlock setup without this file having much defensive logic.

Error handling on TX is intentionally light; `hci_uart_write_work()` notes that bad skbs and partial/error writes are not deeply handled. That keeps the hot path simple but means serdev write anomalies can leave incomplete skbs parked in `hu->tx_skb` until another wakeup path runs.

## Test/Build Signals
Build signals are the exported symbols and linkage from protocol drivers. Runtime signals include successful `hci_register_dev()`, byte/packet counters being updated on traffic, and setup logs when local-version probing fails. A healthy integration path should show serdev RX callbacks processing bytes only after `HCI_UART_PROTO_READY` is set and orderly cleanup without leaked work items or a still-open port.
