# Research: sources/linux/drivers/net/ethernet/hisilicon/hisi_femac.c

## Purpose
Implements the Hisilicon Fast Ethernet MAC platform driver for 10/100 Mbps devices, including MMIO register programming, software TX/RX rings, PHY/reset/clock handling, NAPI, MAC filtering, suspend/resume, and netdev operations.

## Important APIs/Data Structures
Defines `struct hisi_femac_queue` and `struct hisi_femac_priv`. Netdev ops include open, stop, start_xmit, PHY ioctl, set MAC address, and set RX mode. Ettool ops delegate link settings to PHY. Platform match strings include `hisilicon,hisi-femac-v1`, `hisi-femac-v2`, and `hi3516cv300-femac`.

## Control Flow
Probe maps port/global registers, enables clocks, resets MAC/PHY, connects PHY, obtains or randomizes MAC address, adds NAPI, initializes hardware port/filter defaults and software queues, requests IRQ, and registers netdev. Open resets port, writes MAC, refills RX, starts queue/NAPI/PHY, clears and enables interrupts. TX checks hardware and software queue space, maps skb, writes EQ address/length, tracks FIFO usage, and updates stats/BQL. NAPI reclaims TX based on hardware in-use count, drains RX-ready packets, refills RX buffers, clears interrupts, and re-enables masks. RX mode uses perfect filters until unicast/multicast limits force CPU forwarding/promisc.

## Dependencies
Depends on platform/OF, PHYLIB, clocks, reset controls, DMA mapping, circular-buffer helpers, NAPI, and netdevice filtering APIs.

## Integration Points
Built by `CONFIG_HISI_FEMAC`; device tree supplies MMIO resources, clock/reset lines, PHY connection, and optional PHY reset delays.

## Risks
TX reclaim depends on hardware FIFO count matching software `tx_fifo_used_cnt`. RX path subtracts FCS and validates after skb length update. Filter register capacity is small, so overflow changes receive mode. Suspend/resume must restore port state and PHY reset timing.

## Test/Build Signals
Signals include successful OF probe, PHY attach, RX/TX traffic at 10/100 speeds, filter behavior with multiple addresses, suspend/resume recovery, and no inconsistent ring warnings.
