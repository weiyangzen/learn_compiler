# Research: sources/linux/drivers/net/can/usb/nct6694_canfd.c

## Purpose
`nct6694_canfd.c` is a SocketCAN CAN FD platform driver for the Nuvoton NCT6694 USB-attached MFD device. It exposes each CAN FD controller as a netdevice, communicates through the NCT6694 message protocol, handles IRQ-driven RX/TX/error events, programs nominal and data bittiming, and supports static CAN FD mode.

## Important APIs and Data Structures
Packed protocol structures include `nct6694_canfd_setting` for controller mode and NBTP/DBTP timing registers, `nct6694_canfd_information` for FIFO counts and CAN clock, `nct6694_canfd_event` for error/status/RX/TX events and counters, and `nct6694_canfd_frame` for CAN/CAN FD frames.

`struct nct6694_canfd_priv` embeds `can_priv`, `can_rx_offload`, netdevice pointer, parent `struct nct6694`, ordered TX workqueue, one TX frame, one RX frame, per-port event array, and cached bus error counters. Bittiming constants describe nominal and data phase limits. The driver uses `nct6694_read_msg()` and `nct6694_write_msg()` with `struct nct6694_cmd_header` to communicate with the parent MFD.

## Control Flow
Probe allocates a CAN FD port ID from the parent IDA, maps the corresponding IRQ, allocates a candev with one echo slot, reads the CAN clock, initializes TX work, configures SocketCAN clock, bittiming constants, mode and error-counter hooks, forces static CAN FD ctrlmode, adds manual RX offload, stores platform data, and registers the CAN device.

Open calls `open_candev()`, enables RX offload, requests a threaded IRQ, allocates an ordered workqueue, programs controller settings through `nct6694_canfd_start()`, and starts the queue. Start maps SocketCAN ctrlmodes to monitor, non-ISO, and loopback bits; encodes nominal and data timing fields with `FIELD_PREP`; enables transmitter delay compensation for low data BRP; writes the setting command; and marks state active.

Transmit stops the queue, stores the SKB in echo slot 0, and queues `nct6694_canfd_tx_work()`. TX work converts classic or CAN FD SKB fields to the device frame format, writes a deliver command, and on failure frees echo state, updates drop/error stats, and wakes the queue. TX completion is signaled by an IRQ event, which pulls the echo SKB through RX offload echo helpers and wakes the queue.

The threaded IRQ reads event state, handles RX data by reading one frame and queuing a classic or CAN FD SKB, handles lost RX messages with a CAN overflow error SKB, handles state changes using cached counters and SocketCAN state helpers, optionally emits bus error SKBs, handles TX FIFO empty completion, finishes RX offload if anything was handled, and updates cached TEC/REC.

Close stops the queue, switches the controller to listen-only because the hardware cannot be stopped, destroys the workqueue, frees the IRQ, disables RX offload, and closes the CAN device. Remove unregisters the candev, deletes RX offload, frees netdevice memory, disposes the IRQ mapping, and releases the IDA port.

## Dependencies
This file depends on the NCT6694 MFD parent API, platform device infrastructure, IRQ domains, IDA allocation, SocketCAN CAN FD helpers, manual CAN RX offload, netdevice APIs, ordered workqueues, bitfield helpers, and ethtool generic timestamp reporting.

## Integration Points
The platform driver name is `nct6694-canfd`, so it is instantiated by the NCT6694 parent device rather than by a USB ID table in this file. It integrates with parent resources through `dev_get_drvdata(pdev->dev.parent)`, `nct6694->domain`, `nct6694->canfd_ida`, and NCT6694 read/write message commands. SocketCAN integration includes static FD mode, loopback/listen-only/BERR/non-ISO ctrlmodes, error counters, RX offload, echo slot 0, and netdevice lifecycle operations.

## Risks
Only one TX echo slot is allocated, so queue stop/wake correctness is essential. TX work reads `priv->can.echo_skb[0]`; workqueue destruction during close must occur after the queue is stopped and no pending TX work can use freed resources. Stop is implemented as listen-only, so hardware may continue observing bus traffic after close. IRQ state handling computes state from cached counters before updating them from the just-read event, which may lag one event. Event reads use an array sized for two ports and index by `dev_port`, so port allocation and IRQ mapping must stay bounded by parent expectations.

## Test and Build Signals
Build signals include successful compilation against the NCT6694 MFD headers and CAN FD helpers. Runtime signals include platform probe creating one netdevice per parent CAN FD function, clock read success, `ip link set canX up type can bitrate ... dbitrate ... fd on` programming settings, IRQ-driven RX frame delivery, TX FIFO empty events completing echo accounting, RX lost events producing overflow errors, bus error reporting when BERR is enabled, and clean remove freeing IDA and IRQ mappings.
