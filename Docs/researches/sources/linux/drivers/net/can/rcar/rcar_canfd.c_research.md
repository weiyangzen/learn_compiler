# Research: sources/linux/drivers/net/can/rcar/rcar_canfd.c

## Purpose
Implements the Renesas R-Car/RZ CAN FD controller driver. It supports multi-channel CAN and CAN FD operation, global controller setup, per-channel netdevices, acceptance filtering, RX/TX common FIFOs, CAN error handling, timestamp/TDC support, platform probing, and system power management.

## Important APIs/Data Structures
- `struct rcar_canfd_global` owns shared MMIO, clocks, reset, IRQs, global mode, channel masks, and per-channel pointers.
- `struct rcar_canfd_channel` embeds `struct can_priv`, NAPI, the channel number, TX state, and a pointer back to global state.
- `struct rcar_canfd_hw_info`, `struct rcar_canfd_regs`, and `struct rcar_canfd_shift_data` abstract Gen3, Gen4, RZ/G2L, and RZ/V2H register offsets and bit shifts.
- Bittiming and TDC constants describe classical, nominal CAN FD, and data-phase timing limits.
- `rcar_canfd_netdev_ops` and `rcar_canfd_ethtool_ops` bind the driver to netdev and ethtool.

## Control Flow
Probe builds global state, detects hardware info from OF match data, maps registers, obtains clocks/resets/IRQs, initializes the global controller, and probes enabled channel nodes as separate CAN netdevices. Opening a channel starts the global block if needed, configures AFL rules, RX FIFO, TX common FIFO, bit timing, and channel interrupts, then enables NAPI and the queue. RX interrupts schedule NAPI; `rcar_canfd_rx_poll()` drains FIFO entries into classical or CAN FD skbs with timestamps. TX writes frame headers/data into the common FIFO, records echo skbs, and completion interrupts free echo skbs. Error paths translate global and channel error flags into SocketCAN error frames and bus state transitions.

## Dependencies
Uses Linux platform/OF, PM, clocks, reset controls, MMIO, NAPI, netdevice queues, CAN FD core, CAN RX offload-style timestamp helpers, and ethtool timestamp reporting.

## Integration Points
Registers as platform driver `rcar_canfd`, matches several Renesas compatibles, registers one netdevice per enabled channel, and shares global interrupts across channels where hardware supplies global IRQ lines.

## Risks
The file carries several hardware-generation abstractions; adding a SoC requires correct register offsets, FIFO geometry, shifts, IRQ layout, and channel masks. Global resources are shared by channels, so open/close and suspend/resume ordering are high-risk. CAN FD TDC and FIFO payload layout differ by generation.

## Test/Build Signals
Useful build coverage includes Gen3, Gen4, and RZ compatible paths with CAN FD enabled. Runtime signals are successful channel registration, classical and FD frame loop tests, bitrate/data-bitrate/TDC validation, RX FIFO overrun reporting, bus-off recovery, multi-channel open/close, and suspend/resume while channels are active.
