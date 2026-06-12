# Research: sources/linux/include/linux/smsc911x.h

## Purpose
Defines platform data for SMSC LAN911x/LAN921x Ethernet controllers so board or platform-device code can describe bus width, IRQ wiring, PHY routing, MAC address policy, FIFO byte swapping, and register offset shifting.

## Important APIs/Data Structures
`struct smsc911x_platform_config` carries `irq_polarity`, `irq_type`, `flags`, `phy_interface`, optional `mac[ETH_ALEN]`, and `shift`. Flag macros select 16-bit or 32-bit access, internal or external PHY, MAC preservation, and FIFO swapping. IRQ macros describe active-low/high and open-drain/push-pull wiring.

## Control Flow
The header has no executable flow. The Ethernet driver consumes the structure during probe, chooses register access width, configures PHY connection and IRQ behavior, applies MAC address handling, and uses `shift` when calculating register addresses.

## Dependencies
Depends on `<linux/phy.h>` for `phy_interface_t` and `<linux/if_ether.h>` for `ETH_ALEN`. Consumers also rely on common `BIT()` definitions for the flags.

## Integration Points
This is the board-data contract between platform setup and the SMSC911x network driver. The values must match physical bus wiring, interrupt controller configuration, and PHY topology.

## Risks
Wrong width flags can break all register access. Incorrect PHY force flags can prevent link. FIFO swap and MAC-save behavior are board-specific and can corrupt packets or produce invalid addresses if misused.

## Test/Build Signals
Build coverage comes from SMSC911x platform users and the network driver. Runtime signals include successful probe, valid register reads, working IRQ delivery, PHY link negotiation, and expected MAC assignment.
