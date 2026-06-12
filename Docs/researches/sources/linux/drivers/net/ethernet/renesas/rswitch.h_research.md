# Research: sources/linux/drivers/net/ethernet/renesas/rswitch.h

## Purpose
`rswitch.h` is the central shared header for the Renesas Ethernet Switch driver. It defines register offsets and bits, descriptor formats, queue state, per-port state, forwarding-table state, private driver state, iteration macros, constants, and the small API exposed between R-Switch translation units.

## Important APIs and Data Structures
- Register definitions and bit masks cover TOP, COMA, ETHA/RMAC, GWCA, forwarding, MAC learning/ageing, descriptor, queue, and interrupt blocks.
- Iteration macros include `rswitch_for_all_ports()`, `rswitch_for_each_enabled_port()`, and reverse continuation helpers.
- Descriptor structures include `struct rswitch_desc`, `struct rswitch_ts_desc`, `struct rswitch_ext_desc`, and `struct rswitch_ext_ts_desc`.
- `struct rswitch_etha` models one Ethernet agent/MAC port, including MDIO/PHY interface, MAC address, link speed, and initialization guard.
- `struct rswitch_gwca_queue` models TX, RX, and timestamp queues with DMA ring state, queue indices, skb/unmap arrays, RX buffers, and direction metadata.
- `struct rswitch_gwca` groups GWCA queues, linkfix table, timestamp queue, IRQ bitmaps, and queue allocation bitmap.
- `struct rswitch_device` is one netdevice/port, with NAPI, TX/RX queues, timestamp skb storage, bridge offload state, ETHA pointer, port number, PHY/SerDes, and disabled state.
- `struct rswitch_private` is global switch state: platform device, MMIO base, Gen4 PTP helper, port array, opened-port bitmap, GWCA, ETHA array, MAC forwarding table, port list, interrupt lock, clock, offload bridge pointer, and timestamp controls.
- Cross-file APIs are `is_rdev()` and `rswitch_modify()`.

## Control Flow
This header is declarative, but it defines how R-Switch code organizes runtime state. Core driver code allocates and initializes `rswitch_private`, each `rswitch_device`, `rswitch_etha`, and GWCA queues. `rswitch_l2.c` uses bridge fields and forwarding register masks to enable or disable hardware learning/forwarding. PTP integration is represented by the `rcar_gen4_ptp_private` pointer.

## Dependencies
The header depends on kernel networking, PHY, platform, bitops, endian, DMA, NAPI, clock, and PTP helper types through users. It assumes the R-Switch hardware has three external ports, five agents, fixed queue limits, and the specific register map encoded by the enum and macros.

## Integration Points
`rswitch_l2.c` consumes bridge/offload fields, iteration macros, forwarding register bits, and `rswitch_modify()`. The core R-Switch source, not listed here, is expected to provide `is_rdev()` and `rswitch_modify()` and to initialize the structures. `rcar_gen4_ptp.h` integration appears through the PTP private pointer. Netdevice, switchdev, PHY, MDIO, DMA, and interrupt paths all share this state layout.

## Risks
This header is a large hardware contract; register or bitfield errors can affect multiple driver paths. Fixed constants such as port count, queue count, descriptor sizes, and timestamp tag count must match hardware and core-driver assumptions. Shared bridge offload fields are modified by notifier paths and must stay coherent with port open state. The state structures mix per-port and global fields, so ownership boundaries must be clear to avoid races in TX/RX, PTP, and switchdev paths.

## Test and Build Signals
Build signals include successful compilation of `rswitch_main.o` and `rswitch_l2.o` against this header, plus successful linkage to `rcar_gen4_ptp` when selected. Runtime signals include port registration, queue allocation, TX/RX, timestamping, bridge join/leave handling, STP state updates, hardware learning/forwarding toggles, and clean teardown with all queues and port state released.
