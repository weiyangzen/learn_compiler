# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/hwif.h

## Purpose
This header defines the STMMAC hardware abstraction layer. It declares callback structures for descriptors, DMA, MAC, PTP/hardware timestamping, descriptor mode, traffic control, MMC counters, EST, and VLAN, plus wrapper macros that safely dispatch through `priv->hw`.

## Important APIs/Data Structures
- `struct stmmac_desc_ops` covers descriptor lifecycle, status, timestamps, RSS, VLAN, source address insertion, secondary buffers, and TBS.
- `struct stmmac_dma_ops` covers DMA reset/init, channel/ring programming, interrupts, feature probing, TSO, SPH, TBS, and FIFO modes.
- `struct stmmac_ops` covers MAC core setup, queue routing, filters, flow control, EEE/LPI, safety, RX parser, PPS, RSS, L3/L4 filters, ARP offload, and FPE mapping.
- `struct stmmac_hwtimestamp`, `stmmac_mode_ops`, `stmmac_tc_ops`, `stmmac_mmc_ops`, `stmmac_est_ops`, and `stmmac_vlan_ops` define the other hardware callback surfaces.
- `stmmac_do_callback()` and `stmmac_do_void_callback()` return `-EINVAL` when a callback is absent.

## Control Flow
This file provides inline macro dispatch rather than executable driver flow. Runtime flow is that core driver code calls `stmmac_*` macros, which check whether the selected hardware table implements the requested callback and invoke it when present.

## Dependencies
- Includes networking and traffic-control kernel headers plus `linux/stmmac.h`.
- Requires forward declarations for STMMAC private structures, descriptor types, TC offload structures, and VLAN/MMC/EST support.
- Exports core version register offsets and external callback table declarations used by `hwif.c`.

## Integration Points
- Every selected hardware implementation plugs into these structures.
- Core driver files use the macros to avoid direct dependencies on specific MAC generations.
- Missing callback behavior is visible to callers as `-EINVAL` for returning operations or no-op success/failure status for void wrappers.

## Risks
- Callback wrappers do not enforce semantic capability checks; callers must handle `-EINVAL` and know when a callback is optional.
- Void wrappers return an int result, but many callers ignore it, so missing optional behavior may be silent.
- Callback signatures are broad ABI inside the driver; changing them requires coordinated edits across every hardware generation.

## Test/Build Signals
- Build failures appear quickly if any operation table has incompatible function signatures.
- Runtime validation includes successful hardware selection followed by callback-driven TX/RX, DMA setup, timestamps, ethtool features, TC offloads, MMC reads, EST config, and VLAN filtering.
