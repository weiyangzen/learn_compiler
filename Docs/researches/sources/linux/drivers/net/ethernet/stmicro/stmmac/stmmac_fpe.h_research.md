# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_fpe.h

## Purpose
This header declares the STMMAC Frame Preemption/MAC Merge helper API and exported per-core FPE register layouts.

## Important APIs/Data Structures
- `stmmac_fpe_supported()` reports whether FPE is usable for the selected hardware.
- `stmmac_fpe_init()` initializes ethtool MMSV state.
- `stmmac_fpe_irq_status()` handles FPE status interrupts.
- `stmmac_fpe_get_add_frag_size()` and `stmmac_fpe_set_add_frag_size()` access the hardware additional fragment size field.
- `dwmac5_fpe_map_preemption_class()` and `dwxgmac3_fpe_map_preemption_class()` map ethtool preemptible classes to queues.
- Extern declarations expose `dwmac5_fpe_reg` and `dwxgmac3_fpe_reg`.

## Control Flow
This file has no executable control flow. It declares functions implemented in `stmmac_fpe.c` and consumed by hardware setup, ethtool, and interrupt paths.

## Dependencies
- Includes Linux type and netdevice declarations.
- Forward declares `struct stmmac_priv`.
- Uses `struct stmmac_fpe_reg`, which is defined in the implementation but referenced through pointers.

## Integration Points
- `hwif.c` stores FPE register tables in `priv->fpe_cfg.reg`.
- `stmmac_ethtool.c` calls support, fragment size, and MM state helpers.
- XGMAC/GMAC MAC ops reference the preemption class mapping callbacks.

## Risks
- The register layout type is intentionally opaque to users of this header; consumers must not dereference without the implementation definition.
- Callers must check support before using helpers that expect a valid register table.

## Test/Build Signals
- Build coverage comes from `stmmac_fpe.c`, `hwif.c`, and `stmmac_ethtool.c`.
- Runtime validation includes MM capability reporting, FPE IRQ handling, and preemption class configuration.
