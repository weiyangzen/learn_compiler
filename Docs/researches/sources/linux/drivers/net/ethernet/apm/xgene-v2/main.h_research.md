# Research: sources/linux/drivers/net/ethernet/apm/xgene-v2/main.h

## Purpose
- This header is the shared private contract for the X-Gene Ethernet v2 driver.
- It gathers Linux dependencies and sibling driver headers, defines common frame/IRQ constants, and declares the private resource, stats, and per-device state structures.

## Important APIs/Data Structures
- `struct xge_resource` stores the mapped CSR base, PHY mode, and IRQ.
- `struct xge_stats` stores software TX/RX packet, byte, and RX error counters.
- `struct xge_pdata` ties together resources, TX/RX rings, platform device, IRQ name, MDIO bus, netdev, NAPI, stats, PHY speed, and buffer count.
- Exports `xge_mdio_config()` and `xge_mdio_remove()` for probe/remove use.

## Control Flow
- All v2 C files include this header, so the private state layout defined here is used by probe, datapath, MAC, MDIO, ring, ENET reset, and ethtool code.
- The header establishes `xge_pdata` as the object passed across all v2 helper layers.

## Dependencies
- Includes Linux ACPI, clock, EFI, VLAN, IRQ, IO, module, OF/platform/net/MDIO, prefetch, PHY, platform device, and IP networking headers.
- Includes local `mac.h`, `enet.h`, `ring.h`, and `ethtool.h`.

## Integration Points
- Centralizes the v2 driver's private data shared by all six objects in the v2 Makefile.
- The `xge_pdata` fields are consumed by ethtool offset stats, NAPI scheduling, descriptor ownership, MDIO bus callbacks, and MAC speed changes.

## Risks
- Changing `struct xge_pdata` can break ethtool offset-based stats and all sibling modules that dereference it.
- The header includes many Linux subsystem headers, increasing compile coupling for every v2 translation unit.
- `nbufs` is an `u8`; callers should avoid assigning counts larger than the type can represent.

## Test/Build Signals
- Build signal is that all v2 objects compile against the same private structure definitions.
- Runtime signal is coherent sharing of netdev, NAPI, PHY speed, ring, and stats state across modules.
