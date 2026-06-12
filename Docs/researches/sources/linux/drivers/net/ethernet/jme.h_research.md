# Research: sources/linux/drivers/net/ethernet/jme.h

## Purpose
This header defines the hardware contract and private driver state used by `jme.c` for JMicron JMC2x0 PCIe Ethernet adapters. It contains PCI IDs, descriptor formats, ring state, adapter state, MMIO offsets, bit masks, default register values, and small register-access helpers.

## Important APIs/Data Structures
- `PCI_DEVICE_ID_JMICRON_JMC250` and `PCI_DEVICE_ID_JMICRON_JMC260` identify supported devices.
- `struct txdesc` and `struct rxdesc` describe hardware TX/RX descriptors and writeback layouts.
- `struct jme_buffer_info` stores skb, DMA mapping, length, descriptor count, and TX start time per ring slot.
- `struct jme_ring` stores coherent descriptor memory, DMA addresses, buffer metadata, and producer/consumer counters.
- `struct jme_adapter` is the netdev private state containing PCI/netdev pointers, rings, locks, tasklets, work item, cached register values, chip revision data, interrupt/coalescing state, and NAPI.
- Register enums define MAC, PHY, MISC, RSS, interrupt, PCC, PM, SMI, SMB, RX/TX, and chip-mode fields.

## Control Flow
The header has no standalone runtime loop, but it shapes the control flow in `jme.c`. Descriptor flags tell the driver when ownership moves between CPU and hardware. Ring masks and descriptor counters implement wraparound queue traversal. Cached register fields in `struct jme_adapter` let open, link-change, interrupt, suspend, and ethtool paths update hardware consistently. Inline helpers such as `jread32()`, `jwrite32()`, `jwrite32f()`, `smi_reg_addr()`, `smi_phy_addr()`, `is_buggy250()`, and `new_phy_power_ctrl()` centralize register access and revision decisions.

## Dependencies
- Includes `<linux/interrupt.h>` and otherwise assumes Linux networking, PCI, DMA, NAPI, and MII types included by the C file.
- Uses kernel integer, endian, DMA, skb, netdev, atomic, spinlock, tasklet, workqueue, and NAPI types.
- Tightly depends on the JMC2x0 hardware programming model: MMIO register map, descriptor formats, PCI private registers, PHY special registers, and power-management bits.

## Integration Points
- Included directly by `jme.c`; the prototypes at the bottom support functions referenced before definition in that file.
- Exposes constants used for PCI matching, ethtool-visible versioning, interrupt enable masks, WOL setup, and EEPROM access.
- Provides NAPI abstraction macros used by the driver’s poll and open/close paths.
- Register definitions are shared across probe, link management, RX/TX engine setup, interrupt handling, PHY access, and ethtool register dumps.

## Risks
- Descriptor bit definitions are hardware ABI; changing layout, endian annotations, alignment, or ownership bits would break DMA operation.
- Cached default register values such as `RXCS_DEFAULT`, `RXMCS_DEFAULT`, `TXMCS_DEFAULT`, `GPREG0_DEFAULT`, and `GPREG1_DEFAULT` affect broad device behavior.
- Some enum values encode revision-specific workarounds; simplifying them can regress older JMC250/JMC260 hardware.
- `ETH_CRC_LEN` is defined as 2 in this header, which is surprising for Ethernet and should be treated as part of the existing driver contract rather than generalized.

## Test/Build Signals
- Header correctness is validated through `jme.c` compilation under `CONFIG_JME`.
- Sparse/endian and compiler diagnostics are useful because descriptors mix `__le16`, `__le32`, raw byte fields, and DMA addresses.
- Runtime validation is indirect: successful probe, link negotiation, RX/TX with checksum/VLAN/TSO, WOL, EEPROM access, and suspend/resume all exercise these definitions.
