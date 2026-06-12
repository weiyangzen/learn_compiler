# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_est.h

## Purpose
This header defines EST register offsets, bitfields, timing constants, interrupt masks, and the exported EST operation table for STMMAC 802.3 Qbv support.

## Important APIs/Data Structures
- `EST_GMAC4_OFFSET` and `EST_XGMAC_OFFSET` identify EST block offsets for supported cores.
- Control/status bits include EST enable, switch list, drop-frame behavior, PTOV fields, base-time error loop fields, and specific error/status bits.
- GCL indirect access definitions cover control, data, register selectors, and busy bits.
- `dwmac510_est_ops` is declared for hardware interface selection.

## Control Flow
This header has no executable control flow. `stmmac_est.c` uses these definitions to program schedules and handle interrupts.

## Dependencies
- Relies on kernel bit macros such as `BIT` and `GENMASK`.
- Used with `struct stmmac_est_ops` declared in `hwif.h`.

## Integration Points
- `hwif.c` stores EST offsets in `priv->estaddr` for GMAC4/GMAC5/XGMAC entries.
- `stmmac_est.c` programs every register defined here.
- Ettool and stats paths consume the counters triggered by status bits defined here.

## Risks
- PTOV field widths differ between GMAC5 and XGMAC; using the wrong mask can corrupt neighboring control bits.
- `EST_SZ_CAP_HBFQ_MASK()` varies by queue count and must match hardware encoding.
- Indirect GCL register selectors are small constants; schedule programming depends on their exact values.

## Test/Build Signals
- Build coverage comes from `stmmac_est.c` and hardware interface entries.
- Runtime signals include successful taprio/EST offload, interrupt enable behavior, and status decoding on queue-specific errors.
