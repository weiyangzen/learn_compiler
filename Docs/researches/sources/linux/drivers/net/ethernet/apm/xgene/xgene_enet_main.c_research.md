# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_main.c

## Purpose
- This file is the original X-Gene Ethernet driver's main platform/netdev implementation.
- It owns probe/remove/shutdown, resource discovery, ops selection, descriptor and buffer-pool allocation, TX/RX datapath, NAPI/IRQ handling, MTU/MAC address changes, timeout recovery, stats aggregation, and hardware initialization.

## Important APIs/Data Structures
- `xgene_ndev_ops` provides netdev open, stop, start_xmit, set_rx_mode, tx_timeout, get_stats64, set_mac_address, change_mtu, and feature-check callbacks.
- Platform registration uses ACPI IDs `APMC0D05`, `APMC0D30`, `APMC0D31`, `APMC0D3F`, `APMC0D26`, `APMC0D25` and OF compatibles for `apm,xgene-*enet` variants.
- Important internal helpers cover buffer pools, TX descriptor setup, RX frame processing, ring processing, IRQ/NAPI lifecycle, descriptor ring creation/deletion, resource parsing, hardware init, ops selection, and probe/remove.

## Control Flow
- Probe allocates a multiqueue netdev, installs netdev/ethtool ops, discovers resources and firmware match data, selects MAC/port/ring/classifier ops by PHY mode and SoC generation, initializes hardware, sets up optional MDIO/link work, initializes stats, adds NAPI, and registers the netdev.
- Hardware initialization resets the port, creates rings, fills RX buffer/page pools, either initializes the classifier tree for XGMII or programs CLE bypass, sets MTU/speed state, and initializes the selected MAC.
- Open registers IRQs, enables NAPI, starts PHY/link work as appropriate, enables MAC RX/TX, and starts queues; close reverses those steps and drains rings.
- The datapath builds work messages for TX, handles completion rings, decodes RX descriptors, applies errata checks, updates ring counters, and refills buffer pools.

## Dependencies
- Depends on shared private structures and ops from `xgene_enet_main.h`, hardware/register contracts from `xgene_enet_hw.h`, classifier ops, ring2 ops, ethtool functions, PHYLIB/MDIO, GPIO, DMA, NAPI, IRQ, ACPI, and OF APIs.
- Uses ops tables implemented by `xgene_enet_hw.c`, `xgene_enet_sgmac.c`, `xgene_enet_xgmac.c`, `xgene_enet_ring2.c`, and `xgene_enet_cle.c`.

## Integration Points
- This is the integration hub for all original X-Gene driver modules.
- It binds firmware match data and PHY mode to specific MAC, port, ring, and classifier implementations.
- Stats updated in per-ring structures are consumed by get_stats64 and ethtool; MDIO/PHY and delayed link work connect hardware link state to netdev carrier state.

## Risks
- The probe and error paths span many resources: rings, buffer pools, page pools, IRQs, PHY/MDIO, delayed work, and stats allocation all need correct cleanup ordering.
- The file depends on hardware-specific errata handling in RX paths; changes can reintroduce packet drops or checksum/length misclassification.
- Ops selection is sensitive to PHY mode, port ID, and SoC generation; wrong resource parsing selects incompatible ring IDs or MAC ops.
- Complex TX/RX descriptor encoding and multi-ring queue handling make off-by-one, DMA mapping, and refill failures high-risk areas.

## Test/Build Signals
- Build signal is successful link of `xgene-enet.o` with all ops tables and helper functions resolved.
- Runtime signals include platform probe on listed ACPI/OF IDs, successful ring creation and netdev registration, IRQ/NAPI progress, traffic counters increasing, MTU changes, and clean remove/shutdown.
