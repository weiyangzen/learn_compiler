# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_rtr_regs.h

## Purpose
- Auto-generated register map for the `TPC3_RTR` block, labeled as prototype `TPC_RTR`.
- Describes the routing and arbitration fabric around TPC3 for high-bandwidth, low-bandwidth, and debug traffic classes.

## Important APIs/Data Structures
- Exported interface is 150 `#define mmTPC3_RTR_*` address macros.
- Arbitration groups exist for `HBW` and `LBW` read requests, read responses, write requests, and write responses, each split across directions `E/W/N/S/L`.
- Debug-path arbitration is exposed through `DBG_*` and `DBG_*_MAX`.
- Traffic-splitting controls include `SPLIT_COEF_*`, `SPLIT_CFG`, read/write saturation tokens, and timeout registers.
- Address-range steering tables include `HBW_RANGE_*` low/high mask and base arrays plus `LBW_RANGE_MASK_*` and `LBW_RANGE_BASE_*`.
- Miscellaneous fabric controls include `RGLTR`, `RGLTR_WR_RESULT`, `RGLTR_RD_RESULT`, `SCRAMB_EN`, and `NON_LIN_SCRAMB`.

## Control Flow
- No C control flow exists here; the header defines the control surface for router programming.
- The exposed sequence is: choose per-direction arbitration weights, configure split coefficients and timeout limits, define address-hit ranges, then monitor results or debug through regulator/result registers.
- Separate request and response banks imply the fabric can be tuned asymmetrically for ingress and egress pressure.

## Dependencies
- Compile-time dependency is only on the preprocessor.
- Runtime dependency is on low-level router-management code that knows field encodings and when fabric reconfiguration is safe.
- The block conceptually depends on the TPC memory hierarchy described elsewhere in the Goya register set, but those definitions are not embedded here.

## Integration Points
- Integrates with TPC3 memory-routing setup around the compute core and its queue/configuration blocks.
- The `HBW` and `LBW` naming suggests interaction with both high-bandwidth memory paths and lower-bandwidth/local paths.
- This block is a likely source or target when `goya_async_events.h` reports TPC3 decode, ECC, kernel, or queue-side faults and the driver needs fabric-state inspection.

## Risks
- Arbitration and range-table programming errors can create starvation, misrouting, or silent performance collapse without obvious compile-time failure.
- `SCRAMB_EN` and `NON_LIN_SCRAMB` are sensitive controls; accidental writes could alter address/data path behavior in ways that are hard to diagnose.
- The misspelled `WPLIT_WR_TST_TOLEN` token shows consumers must trust generated names exactly; hand-written wrappers are easy to desynchronize.
- Lack of bitfield definitions in this file increases the chance of partial-register misuse by callers.

## Test/Build Signals
- Inclusion/build success only proves the macro set exists.
- Runtime validation would need hardware stress on HBW/LBW flows, range-hit checks, and fault injection around decode/arbitration edges.
- Regressions would appear as unresolved symbols at build time or, more dangerously, as traffic stalls/timeouts under load on real hardware.
