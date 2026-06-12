# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_fpe.c

## Purpose
This file implements Frame Preemption/MAC Merge support for STMMAC. It connects ethtool MM verification operations to hardware registers, handles FPE interrupts, gets/sets additional fragment size, maps preemptible traffic classes to TX queues for GMAC5 and XGMAC3, and exports per-core FPE register tables.

## Important APIs/Data Structures
- `struct stmmac_fpe_reg` describes MAC FPE, MTL FPE, RX queue control, interrupt enable, and residue queue fields.
- `stmmac_fpe_supported()` checks hardware capability, register table presence, and MAC preemption mapping callback.
- `stmmac_mmsv_ops` supplies ethtool MMSV callbacks for TX enable, PMAC enable, and mPacket sending.
- `dwmac5_fpe_map_preemption_class()` and `dwxgmac3_fpe_map_preemption_class()` implement core-specific TC-to-preemptible-queue mapping.
- `dwmac5_fpe_reg` and `dwxgmac3_fpe_reg` are exported register layouts.

## Control Flow
- Initialization registers ethtool MMSV state and logs if hardware advertises FPE but the driver lacks support pieces.
- TX enable caches and writes EFPE, and assigns the frame preemption residue queue to the last RX queue.
- PMAC enable modifies MAC interrupt enable under `irq_ctrl_lock`, with a dummy status read to clear pending masked events.
- IRQ status reads the clear-on-read MAC FPE status register, converts bits to ethtool MMSV events, and logs debug messages.
- Preemption class mapping converts traffic classes to TX queue bitmasks and writes MTL FPE preemption fields; XGMAC additionally programs queue-to-TC maps.

## Dependencies
- Includes `stmmac.h`, `stmmac_fpe.h`, `dwmac4.h`, `dwmac5.h`, and `dwxgmac2.h`.
- Uses ethtool MM/MMSV helpers and netlink extack error reporting.
- Depends on platform queue configuration and TX scheduling algorithm.

## Integration Points
- `hwif.c` installs the FPE register table and MAC `fpe_map_preemption_class` callback for capable cores.
- `stmmac_ethtool.c` calls get/set MM and MM stats helpers exposed here.
- `dwxgmac2_core.c` publishes XGMAC preemption mapping through its MAC ops table.
- MMC counters provide user-visible MM statistics.

## Risks
- MAC FPE status is clear-on-read, so only the IRQ handler should read it.
- GMAC5 cannot program many-to-one TC mapping in hardware and enforces scheduling/weight restrictions in software.
- XGMAC mapping rewrites queue-to-TC mapping and must restore defaults when no traffic classes remain.
- Register table presence is required even if hardware capability is advertised.

## Test/Build Signals
- Build should link FPE register tables and mapping callbacks referenced by `hwif.c`.
- Runtime validation uses ethtool MM get/set, verification mPackets, FPE interrupts, additional fragment size changes, and preemptible class mapping under mqprio.
