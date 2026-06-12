# Research: sources/linux/drivers/net/can/flexcan/flexcan-core.c

## Purpose
`flexcan-core.c` is the main SocketCAN platform driver for NXP/Freescale FlexCAN controllers. It binds platform/OF devices, configures clocks, optional transceiver/regulator power, endian register access, SoC-specific quirks, CAN/CAN FD bit timing, RX offload, TX mailbox operation, error reporting, suspend/resume, runtime PM, and wake-capable stop modes.

## Important APIs/Data Structures
- `struct flexcan_regs` models the FlexCAN MMIO register block, including MCR/CTRL/ESR, masks, mailboxes, FIFO filter table, CAN FD registers, and error-correction registers.
- `struct flexcan_mb` models one message buffer with control, ID, and up to 64 bytes of data.
- `struct flexcan_priv` comes from `flexcan.h` and stores `can_priv`, `can_rx_offload`, register access callbacks, clocks, IRQs, mailbox geometry, RX/TX interrupt masks, stop-mode metadata, and feature quirks.
- Device-type tables such as `fsl_imx8mp_devtype_data`, `fsl_lx2160a_r1_devtype_data`, and `nxp_s32g2_devtype_data` map compatible/platform IDs to quirk bitmasks.
- `flexcan_netdev_ops` exposes `ndo_open`, `ndo_stop`, and `ndo_start_xmit`; `flexcan_probe()` installs `flexcan_ethtool_ops` from the companion ethtool file.
- `flexcan_bittiming_const`, `flexcan_fd_bittiming_const`, and `flexcan_fd_data_bittiming_const` provide classic CAN and CAN FD timing ranges to the CAN core.

## Control Flow
Probe starts in `flexcan_probe()`: it obtains optional `xceiver` regulator and PHY, discovers clock frequency from firmware data or `ipg`/`per` clocks, maps MMIO, validates quirk combinations, allocates one-echo-slot CAN netdev, assigns endian-aware `read`/`write` callbacks, enables runtime PM, calls `register_flexcandev()`, and configures stop mode. `register_flexcandev()` enables clocks, selects the clock source, probes mailbox count/size, initializes masks, sets CAN FD capability when available, and registers the CAN device.

Opening the netdev runs `flexcan_open()`: runtime PM resumes clocks, `open_candev()` validates CAN state, the transceiver is enabled, RX offload is configured, the chip is started, NAPI/RX offload is enabled, IRQs are requested, hardware interrupts are unmasked, and the TX queue starts. Closing reverses this sequence, disables IRQs/offload, freezes/disables the chip, disables transceiver power, closes the CAN device, and drops the runtime PM reference.

`flexcan_chip_start()` is the central hardware initialization path. It enables and soft-resets the controller, initializes RAM/ECC when supported, programs bit timing, enters freeze mode, writes MCR/CTRL/CTRL2/FDCTRL according to mode and quirks, initializes RX mailbox or RX FIFO layout, clears masks and filters, applies memory-error workarounds, then unfreezes the controller and marks the CAN state active.

TX uses a single active mailbox. `flexcan_start_xmit()` stops the queue, converts the skb CAN/CAN FD frame to FlexCAN ID/control/data words, stores the echo skb in slot 0, writes the TX mailbox, and applies the ERR005829 reserved-mailbox inactive write sequence. The TX-complete interrupt echoes the skb, clears the mailbox flag, re-inactivates the TX mailbox, and wakes the queue.

RX is delegated to `can_rx_offload`. In mailbox mode, `flexcan_irq()` feeds the RX IFLAG mask to `can_rx_offload_irq_offload_timestamp()`. In FIFO mode it schedules FIFO offload when `FLEXCAN_IFLAG_RX_FIFO_AVAILABLE` is set. `flexcan_mailbox_read()` is the offload callback that reads mailbox/FIFO control, allocates CAN or CAN FD skb, decodes ID/DLC/flags/data, clears the consumed flag, reads the free-running timer to unlock the mailbox, and returns timestamped skb data to the CAN stack.

Error handling is interrupt-driven. `flexcan_irq_state()` interprets ESR state bits and error counters, emits CAN error skbs, calls `can_change_state()`, and invokes `can_bus_off()` on bus-off. `flexcan_irq_bus_err()` translates protocol error bits to `CAN_ERR_*` frames when bus error reporting is enabled.

Power management includes runtime clock gating plus system suspend/resume. Wake-enabled suspend enters FlexCAN stop mode and optionally enables wake IRQs; non-wakeup suspend stops the chip, disables interrupts/transceiver, and selects sleep pinctrl. No-IRQ PM handles wake IRQ masking and runtime PM force suspend/resume, with SCMI stop-mode quirks preserving clocks when required.

## Dependencies
- Linux platform driver, OF matching, PM runtime/system sleep, clocks, regulators, PHY, pinctrl, regmap, and optional i.MX SCFW/SCMI stop-mode integration.
- SocketCAN core APIs: `alloc_candev()`, `register_candev()`, `open_candev()`, `can_change_state()`, `can_bus_off()`, `can_rx_offload_*()`, echo skb helpers, CAN FD DLC helpers, and CAN bit timing structures.
- Linux networking primitives: netdev ops, stats, IRQ handling, NAPI/offload scheduling, skb allocation, and netif queue control.

## Integration Points
- Compatible strings in `flexcan_of_match[]` and platform IDs in `flexcan_id_table[]` select quirk sets.
- `flexcan_ethtool_ops` is supplied by `flexcan-ethtool.c` and shares `struct flexcan_priv`/quirk helpers from `flexcan.h`.
- Device tree/platform data provide clock frequency/source, endian mode, wakeup stop-mode metadata, IRQ topology, and optional transceiver information.
- The CAN core invokes bit timing setup, restart mode handling, bus error counter reads, and netdev TX/open/close callbacks.

## Risks
- Quirk combinations are safety-critical: CAN FD is explicitly rejected for unsupported RX-FIFO layouts, and inconsistent RX mailbox RTR quirks fail probe.
- Register access endian selection must match hardware or all MMIO decoding breaks.
- RX FIFO versus RX mailbox mode affects RTR support, CAN FD support, mailbox geometry, interrupt masks, and ethtool behavior.
- Error-state handling has hardware-specific workarounds for missing warning/passive interrupts; regressions can hide bus-off or warning transitions.
- Suspend/resume and stop-mode paths combine runtime PM, wake IRQs, clocks, pinctrl, and firmware protocols, making ordering bugs plausible.
- Single-mailbox TX means queue wake/stop correctness depends entirely on TX-complete interrupt handling.

## Test/Build Signals
- Builds as the `flexcan` platform driver module/object with GPL v2 metadata.
- Compile coverage must include the companion header and ethtool file because `flexcan_ethtool_ops` and `struct flexcan_priv` are cross-file contracts.
- Useful runtime signals are successful probe logs, `ip link set canX up type can bitrate ...`, CAN FD mode bring-up on FD-capable SoCs, RX/TX traffic, bus-off restart, ethtool private flag changes while down, and suspend/resume with and without wakeup enabled.
