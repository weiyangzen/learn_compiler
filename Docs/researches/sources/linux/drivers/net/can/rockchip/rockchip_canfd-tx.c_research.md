# Research: sources/linux/drivers/net/can/rockchip/rockchip_canfd-tx.c

## Purpose
Implements Rockchip CAN FD transmit handling: netdev `ndo_start_xmit`, register programming for frame headers and payload, echo skb management, TX FIFO queue accounting, retry handling, and TX completion accounting.

## Important APIs/Data Structures
- `rkcanfd_start_xmit()` is the netdevice transmit callback.
- `rkcanfd_get_effective_tx_free()` reports usable TX capacity while accounting for erratum 6.
- `rkcanfd_xmit_retry()` reissues the current TX request after a detected extended-frame corruption.
- `rkcanfd_handle_tx_done_one()` timestamps and completes the echo skb through CAN RX offload.

## Control Flow
Transmit drops invalid skbs through `can_dev_dropped_skb()`, applies netdev subqueue stop logic based on the two-entry TX FIFO, encodes CAN ID, RTR, FD, BRS, and DLC fields, writes payload words to TX data registers, stores the echo skb, advances `tx_head`, and writes a TX request command. Completion is normally driven by self-reception filtering in the RX path; it timestamps the echo skb, completes offload echo delivery, updates stats, and lets RX code advance `tx_tail` and wake the queue.

## Dependencies
Uses SocketCAN skb helpers, netdev queue helpers, CAN RX offload echo helpers, and register/queue helpers from `rockchip_canfd.h`.

## Integration Points
Installed as `.ndo_start_xmit` by the core file. Called by RX erratum handling for retries and TX completion. Shares `tx_head`, `tx_tail`, `can.echo_skb`, and hardware command registers with the rest of the driver.

## Risks
The driver masks regular TX finish interrupts and relies on self-received frames for completion, so RX path correctness is part of TX correctness. Payload writes cast byte data to `u32 *`, relying on skb data alignment and CAN frame layout. Erratum 12 temporarily changes mode around TX commands, making command sequencing hardware-sensitive.

## Test/Build Signals
Test classical and FD transmit, standard and extended IDs, RTR frames, BRS payloads, queue stop/wake behavior under backpressure, TX retry counter paths under erratum 6, and accurate TX packet/byte counters with hardware timestamps on echo frames.
