# Research: sources/linux/drivers/bluetooth/hci_nokia.c
## Purpose
This file implements the Nokia H4+ Bluetooth serdev transport. It wraps a UART-attached controller that requires a Nokia-specific negotiation packet, an alive handshake, firmware download, GPIO-driven reset and wake lines, and runtime power management before ordinary HCI traffic can flow.

## Important APIs/Data Structures
`struct nokia_bt_dev` is the core per-device state holder. It embeds `struct hci_uart`, the GPIO handles (`reset`, `wakeup_host`, `wakeup_bt`), runtime PM and init handshake state (`init_completion`, `init_error`), the TX queue, the partially assembled RX skb, and controller identity fields (`man_id`, `ver_id`).

The protocol-specific packet layouts are `struct hci_nokia_neg_hdr`, `struct hci_nokia_neg_cmd`, `struct hci_nokia_neg_evt`, `struct hci_nokia_alive_hdr`, and `struct hci_nokia_alive_pkt`. The protocol hooks exported through `nokia_proto` are `open`, `close`, `setup`, `flush`, `recv`, `enqueue`, and `dequeue`.

The main external helpers are `h4_recv_buf()` for frame reassembly, `hci_uart_register_device()` for HCI UART registration, `__hci_cmd_sync()` for firmware command submission, and `btbcm_set_bdaddr()` for Broadcom address programming.

## Control Flow
`nokia_bluetooth_serdev_probe()` allocates `nokia_bt_dev`, resolves GPIOs and the `sysclk`, initializes the TX queue, sets word alignment, and registers the HCI UART device with `nokia_proto`.

Bring-up is concentrated in `nokia_setup()`. It disables flow control, forces the device awake with runtime PM, resets the module via `nokia_reset()`, sends the proprietary negotiation packet in `nokia_send_negotiation()`, validates the link with `nokia_send_alive_packet()`, downloads firmware through `nokia_setup_fw()`, then switches to the final baud rate and exposes any controller-specific quirks such as invalid Broadcom BD_ADDR handling.

TX data goes through `nokia_enqueue()`, which prepends the packet type and enforces word alignment, then `nokia_dequeue()`, which toggles the Bluetooth wake GPIO and runtime PM reference only when the queue transitions between empty and non-empty. RX data enters `nokia_recv()`, is framed with `h4_recv_buf()`, and is dispatched either to ordinary HCI handlers or the proprietary negotiation/alive completion paths.

Runtime wake changes from the host GPIO trigger `wakeup_handler()`, which mirrors the remote wake state into runtime PM usage counts and the `rx_enabled` latch.

## Dependencies
The file depends on the Bluetooth HCI core, HCI UART serdev glue, the generic H4 receive parser, the firmware loader, GPIO and clock frameworks, and runtime PM. It also relies on controller-specific Broadcom helpers from `btbcm.h` when the negotiated manufacturer ID is `NOKIA_ID_BCM2048`.

## Integration Points
This driver binds through the serdev bus with OF compatible `"nokia,h4p-bluetooth"`. It consumes `reset`, `host-wakeup`, and `bluetooth-wakeup` GPIOs plus a `sysclk` clock, and it loads firmware from `nokia/bcmfw.bin` or `nokia/ti1273.bin` depending on the negotiated manufacturer ID.

Its `hci_uart_proto` registration plugs into the shared HCI UART stack in `hci_serdev.c`, while its runtime suspend/resume hooks only manage UART flow control rather than full controller state.

## Risks
Bring-up is tightly serialized around completions and hardcoded timeouts, so missing negotiation or alive responses fail the whole setup path. The code also assumes firmware blobs encode host command packets in a specific little-endian container format and silently ignores Nokia transport packet records inside the blob, which could make firmware-format mismatches hard to diagnose.

Wake and PM logic are distributed across IRQ handling, dequeue logic, and setup/close, so ordering bugs could leave the controller wedged awake or asleep relative to the host. The Broadcom-specific BD_ADDR path is also selected only after negotiation succeeds, which means early failures prevent vendor-specific fixups.

## Test/Build Signals
Build-time signals are serdev registration, the OF match table, and the `MODULE_*` metadata. Runtime signals include debug/error logs for reset, negotiation, alive verification, firmware loading, and CTS waits. Successful operation should show the driver completing setup, switching baud rates, and then passing HCI event traffic through `nokia_recv_radio()` or standard H4 framing without `Frame reassembly failed` errors.
