# Research: sources/linux/drivers/net/can/usb/etas_es58x/es58x_core.c

## Purpose

`es58x_core.c` is the common USB, SocketCAN, timestamp, queueing, CRC, RX parser, TX batching, probe, and teardown core for ETAS ES58X adapters. It selects either the ES581.4 classic-CAN protocol operators or the ES582.1/ES584.1 CAN FD operators based on USB IDs and exposes one or two CAN netdevices through SocketCAN.

## Important APIs/Data Structures

- USB driver: `es58x_probe()`, `es58x_disconnect()`, `es58x_driver`, and `es58x_id_table`.
- Common netdevice operations: `es58x_open()`, `es58x_stop()`, `es58x_start_xmit()`, and `es58x_set_mode()`.
- RX/TX URB callbacks: `es58x_read_bulk_callback()` and `es58x_write_bulk_callback()`.
- Exported helper APIs for protocol files: `es58x_can_get_echo_skb()`, `es58x_tx_ack_msg()`, `es58x_rx_can_msg()`, `es58x_rx_err_msg()`, `es58x_rx_timestamp()`, `es58x_rx_cmd_ret_u8()`, `es58x_rx_cmd_ret_u32()`, and `es58x_send_msg()`.
- Internal helpers cover CRC (`es58x_calculate_crc()`, `es58x_check_crc()`), split URB reassembly/recovery, timestamp offset calculation, echo FIFO recovery, URB allocation, and netdev/devlink initialization.

## Control Flow

Probe resolves endpoints, selects parameter/operator tables from `driver_info`, allocates a devlink-backed `struct es58x_device`, parses product info, registers devlink, and creates one candev per channel. Each channel embeds `struct es58x_priv`, registers a devlink physical port, sets timing/control-mode capabilities from the selected parameter table, and registers with SocketCAN.

Opening the first channel allocates RX URBs and requests a device timestamp to calibrate hardware timestamps to kernel real time. Then the channel is opened with `open_candev()`, protocol-specific `enable_channel()` is sent, the open count is incremented, and the queue starts. Closing stops the queue, sends protocol-specific disable, resets echo state, closes the candev, flushes any pending batched TX messages, decrements open count, and frees URBs when the last channel closes.

RX bulk completions pass received data to `es58x_split_urb()`, which handles heartbeat bytes, multiple commands per URB, commands split across URBs, CRC/length/SOF validation, and limited recovery by scanning for the next SOF. Valid commands are dispatched through the selected protocol `handle_urb_cmd()` and then into common CAN RX, echo, timestamp, command-return, and error helpers.

Transmit uses BQL and `netdev_xmit_more()` to batch multiple CAN/CAN FD skbs into one protocol URB. `es58x_start_xmit()` obtains or reuses a TX URB, asks the protocol operator to append a CAN message, queues the echo skb with a ring index derived from `fifo_mask`, updates BQL, and commits the URB when batching should stop. TX completion returns URBs to the idle anchor; actual skb completion is driven by device echo/ack messages.

## Dependencies

The core depends on Linux USB, SocketCAN, CAN FD, netdevice queue/BQL APIs, CRC16, ethtool hardware timestamp operations, devlink, and the local protocol headers/operators (`es581_4.*`, `es58x_fd.*`, and `es58x_devlink.c`). It assumes protocol-specific operators correctly report message lengths, fill headers, and encode/decode command IDs.

## Integration Points

- USB ID table binds ES581.4, ES582.1, and ES584.1 devices.
- `es58x_devlink.c` supplies `es58x_dl_ops` and product-info parsing.
- Protocol implementations supply `es581_4_param`/`ops` and `es58x_fd_param`/`ops`.
- SocketCAN integration includes candev registration, echo skb handling, CAN FD/TDC capability exposure, bus-off handling, and hardware timestamp support.
- Devlink port registration ties each netdevice to a physical devlink port.

## Risks

- RX split/reassembly and recovery are central correctness points; malformed SOF, length, or CRC paths increment errors and can detach devices on critical failures.
- Echo FIFO synchronization is sensitive to packet indexes, bus-off recovery, and batched TX ordering.
- Mixed classic CAN and CAN FD frames cannot share a single FD-family bulk TX URB; the core commits pending TX when frame type changes.
- Timestamp calibration uses a single request/response midpoint approximation and assumes a pending timestamp request is not overwritten.
- Open/close logic relies on rtnl serialization for `opened_channel_cnt`.

## Test/Build Signals

- Build requires successful linkage with all objects in `etas_es58x-y` and kernel configs for USB, CAN_DEV, CAN FD support, devlink, and CRC16.
- Runtime tests should cover ES581.4 and ES58X FD probe, one- and two-channel devices, open/close ordering, timestamp reporting, batched TX with `xmit_more`, RX commands split across URBs, malformed CRC/length handling, bus-off/restart, disconnect with active queues, and devlink info.
- This snapshot contains apparent compile-risk artifacts in `es58x_core.c`, including duplicated `dev_err(dev,` text in `__es58x_msg_num_element()`, duplicated `netdev_warn(netdev,` text in `es58x_can_get_echo_skb()`, and duplicate `return "Reset TX";` in `es58x_cmd_ret_desc()`. Those should be verified by compiling before treating the snapshot as clean.
