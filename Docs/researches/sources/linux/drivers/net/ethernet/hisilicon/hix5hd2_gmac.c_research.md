# Research: sources/linux/drivers/net/ethernet/hisilicon/hix5hd2_gmac.c

## Purpose
Implements the Hisilicon HIX5HD2/GMAC platform Ethernet driver with four hardware descriptor queues, optional scatter-gather capability, MDIO bus support, clock/reset/PHY management, NAPI, timeout recovery, and netdev operations.

## Important APIs/Data Structures
Defines `struct hix5hd2_desc`, `struct hix5hd2_desc_sw`, `struct hix5hd2_sg_desc_ring`, `struct sg_desc`, and `struct hix5hd2_priv`. Netdev ops include open, close, start_xmit, TX timeout, and set MAC address. Platform match data distinguishes `GEMAC_V1` and `GEMAC_V2`/`HW_CAP_TSO` capability.

## Control Flow
Probe maps MAC/control MMIO, enables clocks for setup, handles resets and optional PHY reset delays, registers an MDIO bus, reads PHY mode/handle, requests IRQ, obtains MAC address, allocates descriptor queues and optional SG descriptors, registers NAPI/netdev, then disables clocks until open. Open enables clocks, connects/starts PHY, initializes hardware queues/registers, refills RX free queue, starts queue/NAPI, enables port and interrupts. TX chooses linear or SG descriptor format, maps buffers, posts TX BQ write pointer, and accounts stats. NAPI reclaims TX RQ completions, drains RX BQ packets, refills RX FQ, and re-enables interrupts. Timeout work closes/reopens the device.

## Dependencies
Depends on platform/OF properties, PHYLIB and OF MDIO, clocks, reset controls, DMA coherent/mapping APIs, NAPI, circular-buffer helpers, and ethtool PHY helpers.

## Integration Points
Built by `CONFIG_HIX5HD2_GMAC`; device tree compatible data selects capabilities and supplies PHY/clock/reset resources.

## Risks
SG mapping error cleanup in `hix5hd2_fill_sg_desc` can leave earlier mapped fragments unless callers recover carefully. Close frees DMA descriptors based on TX/RX software arrays and descriptor contents. Optional clocks/resets must tolerate NULL. MDIO read validity logic depends on hardware status polarity.

## Test/Build Signals
Signals include successful MDIO bus registration, PHY link changes updating port mode, TX/RX descriptor pointer movement, SG traffic on capable hardware, timeout recovery, and clean remove.
