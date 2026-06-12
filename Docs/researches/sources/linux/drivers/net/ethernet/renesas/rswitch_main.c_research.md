# Research: sources/linux/drivers/net/ethernet/renesas/rswitch_main.c

## Purpose
This file implements the Renesas R-Switch Ethernet switch platform driver. It owns global switch bring-up, shared Gateway CPU Agent DMA queues, per-port Ethernet TSN Agent setup, netdev creation for enabled `tsn%d` ports, PTP timestamp plumbing, MDIO/PHY/SerDes integration, data and timestamp IRQ handling, suspend/resume, and teardown.

## Important APIs/Data Structures
The main public integration objects are the platform driver `renesas_eth_sw_driver_platform`, `rswitch_netdev_ops`, `rswitch_ethtool_ops`, and the exported helper `is_rdev()`. `rswitch_modify()` is a shared MMIO read-modify-write helper used by this file and companion R-Switch code.

Important state comes from structures declared in `rswitch.h`: `struct rswitch_private` represents the whole switch, `struct rswitch_device` represents one netdev/port, `struct rswitch_etha` represents an ETHA/RMAC agent, `struct rswitch_gwca` represents the shared CPU gateway, and `struct rswitch_gwca_queue` represents RX, TX, or timestamp rings. The file manipulates descriptor types such as `struct rswitch_desc`, `struct rswitch_ext_desc`, `struct rswitch_ext_ts_desc`, and `struct rswitch_ts_desc`.

Key local helpers include mode transitions (`rswitch_gwca_change_mode()`, `rswitch_etha_change_mode()`), queue allocation/formatting (`rswitch_gwca_get()`, `rswitch_gwca_queue_alloc()`, `rswitch_gwca_queue_format()`, `rswitch_gwca_queue_ext_ts_format()`), packet paths (`rswitch_rx()`, `rswitch_tx_free()`, `rswitch_start_xmit()`), and port initialization (`rswitch_ether_port_init_one()`, `rswitch_device_alloc()`, `rswitch_init()`).

## Control Flow
Probe maps the `secure_base` resource, gets the clock, allocates Gen4 PTP state at the S4 GPTP offset, selects a 40-bit DMA mask with 32-bit fallback, allocates the GWCA queue array, enables runtime PM, and calls `rswitch_init()`.

`rswitch_init()` initializes ETHA objects, reads boot MAC addresses, resets and configures COMA/TOP/buffer-pool state, allocates GWCA linkfix and timestamp rings, allocates all port netdevs and their RX/TX queues, configures the forwarding engine, registers the PHC, requests GWCA data and timestamp IRQs, initializes shared GWCA hardware, initializes all enabled Ethernet ports, and registers enabled netdevs.

Opening a port enables the shared timestamp IRQ when the first port opens, enables that port's NAPI and GWCA queue IRQs under the private lock, starts PHY state, starts the netdev queue, and refreshes L2 offload state when bridged. Stopping reverses the per-port IRQ/NAPI/PHY/queue state, disables the timestamp IRQ when the last port closes, and drops pending TX timestamp SKBs.

TX maps the whole skb once, splits it into one or more GWCA descriptors of `RSWITCH_DESC_BUF_SIZE`, writes descriptors in reverse order so the start descriptor is exposed last, stores the skb on the final descriptor, optionally reserves a TX timestamp tag, and kicks `GWTRC`. RX consumes completed extended timestamp descriptors, builds an skb from the first RX fragment, appends later fragments for multi-descriptor frames, applies RX hardware timestamps when enabled, passes packets to GRO, refills buffers, and halts GWCA if refill fails.

Data IRQs read and mask `GWDIS/GWDIE`, acknowledge queue bits, disable per-queue interrupts, and schedule the owning netdev's NAPI. Timestamp IRQs consume the GWCA timestamp ring, look up the port and timestamp tag, complete the saved skb timestamp, and refill timestamp descriptors.

## Dependencies
The file depends on Linux platform, netdev, NAPI, DMA mapping, OF, OF MDIO, PHY, generic PHY/SerDes, PM runtime, sleep PM, ethtool timestamp, socket timestamp, SoC revision matching, and spinlock APIs. It includes `rswitch.h` for core hardware definitions and `rswitch_l2.h` for bridge/switchdev offload notifier integration.

## Integration Points
The OF match table binds `renesas,r8a779f0-ether-switch`. Child `ethernet-ports` nodes supply per-port `reg`, PHY mode, optional `max-speed`, `phy-handle`, `mdio`, and SerDes phandle data. The driver registers one netdev per enabled port named `tsn%d`, exposes physical port names and a shared parent id, and reports the Gen4 PHC through ethtool timestamp info.

The forwarding block is initialized with port-based forwarding from ETHA ports to the GWCA and direct descriptor forwarding from GWCA. Bridge/L2 offload integration is delegated to companion code via `rswitch_register_notifiers()`, `rswitch_unregister_notifiers()`, and `rswitch_update_l2_offload()`.

## Risks
Queue ownership is shared across all ports through one GWCA bitmap and IRQ mask arrays, so allocation, open/stop, and error cleanup ordering must remain consistent. RX refill failure halts the whole GWCA, not just one port. TX timestamp tags are finite per port and use bitmap/SKB pointer ordering barriers; mistakes can leak timestamp skb references or complete the wrong packet.

Mode changes require agent clocks and polling of hardware operation state. Runtime link speed changes are disabled on selected SoC revisions, so SerDes and MAC speed handling must respect `etha_no_runtime_change`. The probe error path is large and must unwind PTP, IRQ, GWCA hardware, port, queue, and runtime PM state in the correct order.

## Test/Build Signals
Build coverage requires `rswitch.h`, `rswitch_l2.h`, the Gen4 PTP helpers, and networking/PHY/PM infrastructure. Probe success should show registered `tsn%d` netdevs and MAC address logs. Runtime signals include successful PHY attach, SerDes init, GWCA mode transition to operation, RX/TX packet movement, NAPI interrupt masking and re-enabling, `ethtool -T` reporting a PHC index, and clean suspend/resume of running ports.
