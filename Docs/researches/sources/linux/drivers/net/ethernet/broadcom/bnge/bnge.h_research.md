# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge.h

## Purpose
This header is the central private interface for the Broadcom ThorUltra `bng_en` driver. It defines driver identity, device state, firmware capability flags, queue and RSS limits, auxiliary RDMA state, doorbell helpers, and core structures shared across BNGE modules.

## Important APIs/Data Structures
- `DRV_NAME`, `DRV_SUMMARY`, and version macros define the driver identity.
- `enum board_idx` currently identifies `BCM57708`.
- `struct bnge_dev` is the main device object, holding PCI/devlink/netdevice pointers, BAR mappings, HWRM state, firmware versions, PF identity, resources, RSS, rings, IRQs, auxiliary RDMA state, link info, and PHY flags.
- `struct bnge_pf_info`, `struct bnge_auxr_priv`, and `struct bnge_queue_info` support PF identity, auxiliary-device wrapping, and queue mapping.
- Firmware and feature enums define capability bits such as HWRM support, RoCE, VLAN offloads, shared channel, UDP GSO, and RSS capabilities.
- Inline helpers include `bnge_is_roce_en()`, `bnge_is_agg_reqd()`, `bnge_writeq()`, and `bnge_db_write()`.

## Control Flow
The header does not own driver flow, but every BNGE module operates through `struct bnge_dev`. `bnge_core.c` allocates and initializes it through devlink, HWRM modules populate firmware and resource fields, netdevice/TXRX modules use queue and ring metadata, ethtool/devlink expose version and stats fields, and auxiliary RDMA code shares BAR, IRQ, and resource information with an auxiliary driver.

## Dependencies
- Includes Linux Ethernet helpers and the generated/packaged HSI firmware interface at `linux/bnge/hsi.h`.
- Includes BNGE resource, backing-memory, and auxiliary RDMA headers.
- References types defined in other BNGE headers such as `bnge_net`, `bnge_irq`, `bnge_hw_resc`, and `bnge_link_info`.

## Integration Points
- Serves as the common include for BNGE PCI core, devlink, ethtool, HWRM, netdevice, resource, auxiliary, and TX/RX code.
- Doorbell helpers integrate ring code with BAR1 doorbell MMIO using 64-bit writes, protected by a spinlock on 32-bit systems.
- `bnge_aux_registered()` is declared for cross-module checks of RDMA auxiliary registration state.

## Risks
- `struct bnge_dev` is broad shared mutable state; initialization order across core, HWRM, resource, netdevice, IRQ, and auxiliary modules must remain consistent.
- Doorbell writes require atomic 64-bit behavior; the 32-bit spinlock path must be used correctly.
- Capability flags sourced from firmware gate many features, so stale or incorrect flag interpretation can expose unsupported offloads.
- Multiple modules rely on limits such as RSS table size, ring stats size, and maximum MTU; mismatches can corrupt stats or resource programming.

## Test/Build Signals
- Compile-time coverage comes from building the full `bng_en` object set against this shared header.
- Runtime validation includes successful firmware registration, resource query, doorbell operation, RSS setup, netdevice creation, ethtool/devlink reporting, and optional auxiliary RDMA exposure.
