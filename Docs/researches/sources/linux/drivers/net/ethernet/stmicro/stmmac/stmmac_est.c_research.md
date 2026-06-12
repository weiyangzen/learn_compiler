# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_est.c

## Purpose
This file implements EST/802.3 Qbv support for STMMAC hardware. It programs gate control list timing registers through an indirect access window, enables/disables EST, configures EST interrupts, and accounts for EST error/status interrupts.

## Important APIs/Data Structures
- `dwmac510_est_ops` exports the EST callback table.
- `est_configure()` applies a `struct stmmac_est` schedule and PTP clock rate.
- `est_irq_status()` decodes EST status, updates `struct stmmac_extra_stats`, clears interrupt sources, and logs rate-limited diagnostics.
- `est_write()` performs indirect register/GCL writes and polls completion.

## Control Flow
- Configuration rejects a zero PTP rate, writes base time, cycle time, time extension, list length, and each GCL entry, then updates the control register.
- PTOV is computed differently for XGMAC and GMAC5 based on PTP rate.
- Enabling sets EST enable, switch list, and drop-frame bits, then enables selected interrupts.
- IRQ handling exits early if no status bits are set, then handles CGCE, HLBS, HLBF, BTRE/BTR loop max, and SW list change independently.

## Dependencies
- Includes `stmmac.h` and `stmmac_est.h`.
- Uses `readl_poll_timeout`, `FIELD_GET`, queue-count masks, and netdev logging helpers.
- Invoked via `stmmac_est_ops` selected by `hwif.c`.

## Integration Points
- Traffic-control taprio paths configure `struct stmmac_est` and call `stmmac_est_configure()`.
- PTP setup supplies the `ptp_rate` needed for PTOV.
- Ettool statistics expose EST counters updated here.
- XGMAC and GMAC5 share the implementation with different register field widths.

## Risks
- GCL indirect writes are timing-sensitive; poll timeout failures must abort programming.
- PTOV calculation depends on valid PTP rate and core type.
- Queue masks assume `txqcnt` is within the supported bit width.
- Some EST errors require clearing auxiliary registers, not only the main status bit.

## Test/Build Signals
- Build should resolve `dwmac510_est_ops` for GMAC5/XGMAC hardware entries.
- Runtime validation includes taprio offload setup, EST enable/disable, GCL programming, PTP-rate changes, and forced/observed EST error counters.
