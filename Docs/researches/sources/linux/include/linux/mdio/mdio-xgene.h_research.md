# Research: sources/linux/include/linux/mdio/mdio-xgene.h

## Purpose
Defines register offsets, bitfield helpers, platform data, and exported routines for Applied Micro X-Gene MDIO hardware used by RGMII/XFI Ethernet blocks.

## Important APIs/Data Structures
- Register constants cover MAC, diagnostic, MDIO CSR, MII management, MIIM, clock/reset, and memory-ready blocks.
- Bitfield helpers `xgene_enet_set_field_value()`, `xgene_enet_get_field_value()`, `SET_VAL`, `SET_BIT`, `GET_VAL`, and `GET_BIT` encode/decode hardware fields.
- `enum xgene_enet_cmd`, MIIM command enum, and `enum xgene_mdio_id` name command and block variants.
- `struct xgene_mdio_pdata` stores clock, device, MMIO bases, MDIO bus, block id, and MAC lock.
- Exported routines read/write MAC registers, perform RGMII MDIO reads/writes, and register PHY devices.

## Control Flow
The X-Gene Ethernet/MDIO driver maps CSR regions, initializes pdata, toggles clocks/resets, encodes command fields, waits for busy/done bits, and exposes MDIO operations to the PHY core.

## Dependencies
Includes bit, spinlock, and type headers; uses clocks, devices, MMIO pointers, `mii_bus`, and `phy_device` types through include context.

## Integration Points
Integrates X-Gene Ethernet MAC blocks with Linux MDIO and PHY layers. The shared helpers support both low-level MAC CSR access and higher-level PHY registration.

## Risks
Duplicate register-name definitions must stay numerically consistent. Bitfield length/position helpers assume `len < 64`; invalid values can overflow. Hardware access must hold `mac_lock` where required and respect busy bits to avoid corrupting MDIO cycles.

## Test/Build Signals
Build signals include X-Gene Ethernet/MDIO drivers. Runtime validation should cover clock/reset sequencing, MAC CSR read/write, RGMII MDIO read/write, PHY registration, and timeout handling around busy/done bits.
