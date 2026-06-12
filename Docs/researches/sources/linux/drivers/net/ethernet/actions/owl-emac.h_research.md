# Research: sources/linux/drivers/net/ethernet/actions/owl-emac.h

## Purpose
This header defines the register map, bit fields, descriptor layout, ring constants, clock names, and private data structures used by the Actions Owl EMAC driver.

## Important APIs/Data Structures
- Register constants cover MAC CSR registers, MDIO command fields, interrupt status/enable bits, DMA command/status fields, flow-control registers, and MAC control mode bits.
- Descriptor constants define RX and TX ownership, error, length, wrap, interrupt, setup-frame, and checksum-related fields.
- Ring sizing constants set a 64-entry RX ring and a 32-entry TX ring.
- `struct owl_emac_ring_desc` is the hardware descriptor shape: status, control, buffer address, and unused second-buffer field.
- `struct owl_emac_ring` tracks coherent descriptor memory, skb arrays, DMA addresses, size, head, and tail.
- `struct owl_emac_priv` is the per-netdev state block with MMIO base, clocks, reset, rings, MDIO bus, NAPI, PHY state, multicast list, reset work, message level, and lock.

## Control Flow
The header has no executable control flow. It provides definitions consumed by `owl-emac.c` for probe-time allocation, reset programming, MDIO transactions, ring preparation, TX/RX descriptor ownership changes, interrupt processing, multicast setup frames, and PM transitions.

## Dependencies
The definitions assume Linux kernel types and macros such as `BIT`, `GENMASK`, `ETH_ALEN`, `ETH_FRAME_LEN`, `ETH_FCS_LEN`, `ETH_DATA_LEN`, `HZ`, `dma_addr_t`, `struct sk_buff`, `struct net_device`, `struct clk_bulk_data`, `struct reset_control`, `struct mii_bus`, `struct napi_struct`, and `phy_interface_t`.

## Integration Points
This header is tightly coupled to `owl-emac.c`; it is not a general external API. Its register and descriptor definitions are the contract between the driver and Owl EMAC hardware. The clock-name array `owl_emac_clk_names` defines required clock IDs `"eth"` and `"rmii"` used by probe.

## Risks
Incorrect bit masks or descriptor field definitions can cause hardware misprogramming, DMA corruption, lost interrupts, or broken link setup. The descriptor address field is 32-bit, matching the driver's 32-bit DMA mask; changing DMA width would require coordinated source changes. Ring sizes and skb reserve/alignment constants influence memory use and packet alignment.

## Test/Build Signals
Build signals are successful inclusion by `owl-emac.c` with no missing kernel types or duplicate definitions. Runtime signals that validate these definitions include successful reset, MDIO access, descriptor DMA operation, interrupt acknowledgement, and correct RX/TX statistics under traffic.
