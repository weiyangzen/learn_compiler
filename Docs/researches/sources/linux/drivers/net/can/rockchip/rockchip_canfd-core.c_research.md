# Research: sources/linux/drivers/net/can/rockchip/rockchip_canfd-core.c

## Purpose
Provides the main Rockchip CAN FD platform driver: SoC match data, clock/reset/runtime-PM setup, bit timing, controller start/stop, interrupt dispatch, CAN error and state handling, netdevice open/close, and device registration.

## Important APIs/Data Structures
- `rkcanfd_devtype_data_rk3568v2` and `rkcanfd_devtype_data_rk3568v3` encode model-specific errata and CAN FD disablement.
- `rkcanfd_bittiming_const` and `rkcanfd_data_bittiming_const` describe nominal and data phase limits.
- `rkcanfd_set_bittiming()` programs nominal/data timing and TDC.
- `rkcanfd_irq()` handles RX, bus-error, state, overflow, and unexpected interrupts.
- `rkcanfd_netdev_ops` installs open, stop, and transmit callbacks.

## Control Flow
`rkcanfd_probe()` allocates a CAN netdev with a two-entry echo FIFO, gets IRQs/clocks/reset/MMIO, fills `struct rkcanfd_priv`, attaches RX offload, and registers the CAN device. Open starts the CAN core, powers the device through runtime PM, resets and configures hardware, enables RX offload, requests the shared IRQ, enables interrupts, and starts the queue. The IRQ acknowledges status first, then calls RX, error, and state handlers before finishing CAN RX offload. Stop disables interrupts, frees the IRQ, disables offload, stops timestamp work, resets hardware, closes the CAN device, and drops runtime PM.

## Dependencies
Uses platform/OF matching, reset controller, bulk clocks, runtime PM, MMIO, netdevice queues, SocketCAN, CAN RX offload, and the split Rockchip TX/RX/timestamp/ethtool helpers.

## Integration Points
Exports the platform driver for `rockchip,rk3568v2-canfd` and `rockchip,rk3568v3-canfd`. Calls into `rockchip_canfd-rx.c`, `rockchip_canfd-tx.c`, `rockchip_canfd-timestamp.c`, and `rockchip_canfd-ethtool.c` through prototypes in the shared header.

## Risks
The driver works around multiple rk3568 errata, including broken CAN FD behavior, FIFO counter issues, and extended-frame TX corruption. Error counter correction is stateful and depends on RX/TX paths decrementing cached counters. Interrupt masking and reset sequencing are critical because some hardware status bits are unreliable.

## Test/Build Signals
Build should validate all split object symbols. Runtime signals include probe logs with RTL revision and errata mask, classical CAN traffic, expected refusal or masking of broken CAN FD mode, RX overflow error frames, bus-off state changes, runtime PM clock gating, and ethtool counters changing when errata paths trigger.
