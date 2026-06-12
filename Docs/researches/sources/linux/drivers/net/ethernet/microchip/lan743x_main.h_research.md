# Research: sources/linux/drivers/net/ethernet/microchip/lan743x_main.h

## Purpose

This header is the central LAN743x hardware and driver-state definition file. It defines register offsets, bit masks, PCI IDs, descriptor formats, adapter substructures, netdev limits, interrupt flags, DMA helpers, and cross-file function prototypes.

## Important APIs/Data Structures

- Register definitions cover PCI identity, strap/config, PMT/WOL, EEPROM/OTP, GPIO, FCT FIFOs, MAC, MDIO, RFE/RSS, SGMII, interrupts, PTP, DMAC, RX/TX channel registers, and statistics.
- `struct lan743x_csr` stores CSR MMIO base and detected chip revision flags.
- `struct lan743x_vector` and `struct lan743x_intr` describe IRQ vectors, masks, handlers, MSI/MSI-X state, and software ISR test state.
- `struct lan743x_tx` and `struct lan743x_rx` store queue/channel state, DMA ring memory, buffer metadata, writeback pointers, NAPI state, and counters.
- `struct lan743x_adapter` combines netdev, mdiobus, PCI device, CSR, interrupts, GPIO, PTP, MAC address, PHY state, TX/RX arrays, PCI11x1x/SGMII variant state, WOL state, phylink, and timestamp filter.
- `struct lan743x_tx_descriptor`, `struct lan743x_rx_descriptor`, and their buffer-info structures define the DMA descriptor contract.
- Prototypes expose CSR access, HS system lock, MAC flow control, SGMII reads, and timestamp mode setters across files.

## Control Flow

This header contains little executable control flow, but many macros shape driver branches. Chip-id macros decide supported devices, interrupt flags select ISR behavior, DMA channel state macros interpret start/stop bits, descriptor bit definitions drive TX/RX ring processing, and interface constants guide phylink/SGMII setup.

## Dependencies

The header includes Linux PHY and phylink definitions plus `lan743x_ptp.h`. It assumes kernel networking, PCI, DMA, NAPI, skb, bit-operation, and wake-on-LAN types are visible through included headers in C files.

## Integration Points

- Included by `lan743x_main.c` and `lan743x_ethtool.c`.
- Register constants are used by ethtool register dumps, EEPROM/OTP access, RSS access, stats, WOL, and the main datapath.
- PTP and GPIO state embedded in `struct lan743x_adapter` links this core driver with companion helper files.
- Public prototypes allow ethtool to acquire HS locks and read SGMII registers, and allow PTP/hwtstamp paths to adjust TX/RX timestamping.

## Risks

- The header is highly order- and value-sensitive; descriptor layout, ring size masks, register offsets, and enum values must match hardware.
- `LAN743X_USED_*` compile-time channel limits must remain within maximum macros or the preprocessor errors trigger.
- `struct lan743x_adapter` is shared across subsystems; changing fields can affect probe, ethtool, PM, PTP, phylink, and data paths.
- DMA address helper behavior differs when `dma_addr_t` is not 64-bit, so high-address support relies on the architecture configuration.
- The ethtool register dump and stats code depend on many register definitions retaining stable meanings.

## Test/Build Signals

Compile signals include all users resolving register macros, descriptor bits, struct members, and exported prototypes. Runtime validation comes from successful chip-id detection, CSR mapping, interrupt vector setup, DMA ring operation, ethtool stats/register reads, MDIO/SGMII access, PTP timestamping, and WOL register programming.
