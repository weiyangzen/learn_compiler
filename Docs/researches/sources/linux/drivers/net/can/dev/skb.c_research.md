# Research: sources/linux/drivers/net/can/dev/skb.c

## Purpose
`skb.c` implements SocketCAN SKB allocation, validation, local echo, and echo completion helpers. It is the common data-plane glue used by CAN controller drivers.

## Important APIs/data structures
- Exports `can_put_echo_skb()`, `can_get_echo_skb()`, `__can_get_echo_skb()`, `can_free_echo_skb()`, `can_flush_echo_skb()`, `alloc_can_skb()`, `alloc_canfd_skb()`, `alloc_canxl_skb()`, `alloc_can_err_skb()`, and `can_dropped_invalid_skb()`.
- Uses per-device `can_priv::echo_skb[]` slots allocated by `alloc_candev()`.
- Uses CAN SKB extension metadata for incoming interface index and frame length.

## Control flow
TX paths validate outgoing SKBs and place echo copies into an indexed echo slot if the device supports local echo. TX completion retrieves the echo SKB, timestamps it if needed, updates loopback packet type, injects it into RX, and returns payload length for stats. Allocation helpers create initialized CAN, CAN FD, CAN XL, and error SKBs for receive/error paths. Invalid outgoing SKBs are freed and counted as drops.

## Dependencies
- Depends on CAN core SKB extension helpers from `<net/can.h>` and `<linux/can/dev.h>`.
- Controller drivers must set `IFF_ECHO` if hardware/software echo completion is supported.
- Frame length accounting uses `can_skb_get_data_len()` and optional extension metadata.

## Integration points
- CC770, CTU, dummy CAN, and ESDACC all use echo helpers and CAN SKB allocation.
- RX paths use `alloc_can_skb()`/`alloc_canfd_skb()`/`alloc_can_err_skb()` before `netif_rx()` or `netif_receive_skb()`.

## Risks
- Echo slot indexes must stay within `echo_skb_max`; violations log driver bugs.
- Drivers must serialize echo slot access when concurrent TX completions are possible.
- If `IFF_ECHO` is absent, PF_CAN fallback echo behavior differs from driver-managed echo.
- CAN XL allocation enforces min/max data length before SKB allocation.

## Test/build signals
- Always included in `can-dev.o` when `CONFIG_CAN_DEV` is enabled.
- Tests should cover echo put/get/free/flush, invalid SKB drop paths, CAN FD flag initialization, CAN XL length bounds, and timestamp propagation on echo completion.
