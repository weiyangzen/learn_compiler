# Research: sources/linux/drivers/net/can/rcar/rcar_can.c

## Purpose
Implements the classic CAN controller driver for Renesas R-Car SoCs. It exposes one SocketCAN network device backed by the R-Car mailbox/FIFO controller, handles controller mode transitions, CAN bit timing, error reporting, transmit completion, receive polling, platform probing, and suspend/resume.

## Important APIs/Data Structures
- `struct rcar_can_regs` maps the controller register layout, including mailbox, FIFO, interrupt, error, and bit-timing registers.
- `struct rcar_can_priv` embeds `struct can_priv`, a NAPI object, mapped registers, clocks, and TX FIFO bookkeeping.
- `rcar_can_netdev_ops` wires `ndo_open`, `ndo_stop`, and `ndo_start_xmit`.
- `rcar_can_ethtool_ops` exposes CAN timestamp information through `can_ethtool_op_get_ts_info`.
- `rcar_can_bittiming_const` describes the hardware timing limits used by the CAN core.

## Control Flow
`rcar_can_probe()` allocates a CAN netdev, maps registers, selects and enables a CAN clock source, installs CAN core callbacks, adds NAPI, and registers the device. `rcar_can_open()` opens the CAN device, enables clocks, requests the IRQ, starts NAPI, initializes FIFOs and filters, programs bit timing, enables interrupts, and starts the network queue. Transmit uses `rcar_can_start_xmit()` to encode a CAN frame into the TX FIFO mailbox and place an echo skb. `rcar_can_interrupt()` dispatches TX, RX, and error interrupt causes; receive work is deferred to `rcar_can_rx_poll()`, which drains the RX FIFO and hands frames to the CAN stack. Stop/close disables interrupts, stops NAPI, returns echo buffers, halts the controller, and releases runtime resources.

## Dependencies
Uses the Linux platform-driver, clock, resetless MMIO, NAPI, netdevice, ethtool, and CAN device APIs. Hardware description comes from OF compatible strings and clock names.

## Integration Points
Registers as `rcar_can` through `module_platform_driver()`. It integrates with SocketCAN via `register_candev()`, with the platform bus via `of_device_id`, and with power management through `DEFINE_SIMPLE_DEV_PM_OPS`.

## Risks
Clock-source selection is device-tree sensitive and rejects unsupported clocks. FIFO and mailbox offsets are fixed to this controller generation, so register-layout drift would break frame movement. Interrupt handling must preserve ordering between FIFO drains, TX echo completion, and error state changes.

## Test/Build Signals
Build coverage requires the R-Car CAN Kconfig path and CAN core. Runtime signals include successful platform probe, correct bitrate programming, `ip link set canX up type can bitrate ...`, TX echo completion, RX traffic under NAPI, error-frame reporting when bus-error reporting is enabled, and suspend/resume with the interface up and down.
