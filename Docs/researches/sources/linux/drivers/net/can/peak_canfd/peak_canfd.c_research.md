# Research: sources/linux/drivers/net/can/peak_canfd/peak_canfd.c

## Purpose
`peak_canfd.c` implements the shared PEAK uCAN CAN FD netdevice logic used by PEAK-System adapters. It translates SocketCAN operations to uCAN commands/messages, handles RX/status/error messages from hardware transports, manages echo skbs, bittiming, modes, hardware RX timestamps, and allocation of PEAK CAN FD netdevices.

## Important APIs/data structures
The core private state is `struct peak_canfd_priv` from `peak_canfd_user.h`. This file defines nominal/data bittiming constants, uCAN command construction helpers (`pucan_add_cmd`, timing/mode/filter/options commands), RX handlers for CAN frames, error counters, status changes, and cache critical overflow, plus netdevice ops and ethtool timestamp ops. Public functions are `alloc_peak_canfd_dev()`, `peak_canfd_handle_msg()`, and `peak_canfd_handle_msgs_list()`.

## Control flow
Transport probe calls `alloc_peak_canfd_dev()` and fills transport callbacks for command writes and TX DMA/message allocation. Opening sends reset, configures CAN FD ISO/non-ISO and error reporting options, installs accept-all standard filters, starts normal or listen-only mode, and issues an RX barrier. Receiving the barrier status allows the transport to enable TX and wake the queue. TX allocates a transport TX message, encodes CAN/CAN FD flags, stores an echo skb with `client` as echo index, may stop the queue based on echo slots or transport room, and calls the transport write callback. RX message lists are parsed by type and converted into CAN/CAN FD skbs, error frames, state changes, or overflow reports.

## Dependencies
This file depends on Linux CAN dev helpers, PEAK uCAN protocol definitions from `<linux/can/dev/peak_canfd.h>`, netdevice/ethtool APIs, and transport callbacks supplied through `struct peak_canfd_priv`.

## Integration points
`peak_pciefd_main.c` supplies the PCIe transport implementation for command I/O, DMA-backed TX allocation, and RX list delivery. Userspace sees standard SocketCAN netdevices with CAN FD, loopback, listen-only, three-sample, non-ISO, and bus-error-reporting controls.

## Risks
The shared logic assumes transport callbacks are installed before open. Echo skb ring management is protected by `echo_lock`; mismatch between echoed `client` values and echo slots will stall TX accounting. The RX barrier is the handoff point for TX path readiness. Hardware timestamps are in microseconds and converted to ns; unit mistakes would affect userspace timestamping.

## Test/build signals
Build should resolve uCAN protocol types and transport callbacks. Runtime tests should cover open/start barrier, classic and CAN FD TX/RX, loopback/self-receive echo behavior, queue stopping/waking, status-driven bus-off/passive/warning transitions, error counter updates, RX overflow frames, and hwtstamp get/set behavior.
