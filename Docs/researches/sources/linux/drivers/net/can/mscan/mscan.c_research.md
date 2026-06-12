# Research: sources/linux/drivers/net/can/mscan/mscan.c

## Purpose
`mscan.c` is the generic SocketCAN driver core for Freescale/Motorola MSCAN controllers. It handles controller modes, bittiming registers, TX buffer scheduling, RX NAPI polling, error frames, bus-off behavior, open/close, and registration helpers used by MPC5xxx glue.

## Important APIs/data structures
The file uses `struct mscan_priv` and `struct mscan_regs` from `mscan.h`. It defines `mscan_bittiming_const`, a hardware-state-to-CAN-state map, netdevice ops, ethtool timestamp info, and exported-in-composite helpers `alloc_mscandev()`, `register_mscandev()`, and `unregister_mscandev()`. TX uses three hardware buffers represented by `tx_queue_entry` and flags such as `F_TX_PROGRESS`, `F_TX_WAIT_ALL`, and `F_RX_PROGRESS`.

## Control flow
`alloc_mscandev()` creates a CAN netdevice, installs netdev ops/NAPI, sets bittiming and mode callbacks, and initializes TX queue entries. Platform glue fills register base, IRQ, type, and clock, then `register_mscandev()` enables the controller, programs accept-all filters, enters init mode, and registers the netdevice. Open enables clocks, opens the CAN device, enables NAPI, requests IRQ, applies listen-only mode, starts the controller, and starts the queue. TX selects a free hardware buffer, encodes standard or extended IDs and payload into registers, stores an echo skb, and enables TX interrupts. IRQ handles TX completions directly and disables RX interrupts before scheduling NAPI for RX/error processing. Close disables queue, NAPI, interrupts, returns to init mode, closes CAN, frees IRQ, and disables clocks.

## Dependencies
The core depends on CAN dev/error helpers, netdevice/NAPI, Linux list API, MMIO byte/big-endian accessors, clocks stored by platform glue, and the register definitions in `mscan.h`.

## Integration points
`mpc5xxx_can.c` supplies hardware resources and calls the registration helpers. Userspace interacts through SocketCAN. Error handling integrates with CAN state tracking and `can_bus_off()`.

## Risks
TX ordering is complicated by three hardware buffers where lower buffer IDs have higher priority; the driver adjusts `cur_pri` and can stop the queue until all active buffers complete. Bus-off behavior differs for MPC5121 and older variants. RX processing disables receive interrupts while NAPI runs; failing to restore `shadow_canrier` would stall RX. Source text in this subset shows odd stray braces/comment characters around some blocks, so syntax should be verified against the intended tree during build.

## Test/build signals
Build should compile the composite `mscan-mpc5xxx` module. Runtime tests should cover standard and extended CAN frames, RTR frames, listen-only mode, three-sample bittiming, TX echo completion, RX overflow/error frames, bus-off and manual restart, and open/close clock/IRQ balancing.
