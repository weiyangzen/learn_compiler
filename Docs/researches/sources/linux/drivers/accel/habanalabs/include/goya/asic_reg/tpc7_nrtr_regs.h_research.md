# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_nrtr_regs.h

## Purpose
- Auto-generated register map for `TPC7_NRTR`, labeled as prototype `IF_NRTR`.
- Provides a narrower routing/control surface than the full `RTR` headers, focused on credit limits, split policy, range steering, regulator results, and scrambling for TPC7.

## Important APIs/Data Structures
- Exports 102 `#define mmTPC7_NRTR_*` constants.
- Credit controls `HBW_MAX_CRED` and `LBW_MAX_CRED` are unique to this header and replace the full per-direction request/response arbitration families seen in `RTR` blocks.
- Debug arbitration remains present through `DBG_*` and `DBG_*_MAX`.
- Traffic splitting is controlled by `SPLIT_COEF_*`, `SPLIT_CFG`, read/write saturation, token reset, and timeout registers.
- Address-range steering remains present through `HBW_RANGE_*` low/high mask/base arrays and `LBW_RANGE_MASK_*`/`LBW_RANGE_BASE_*`.
- Additional controls include `RGLTR`, read/write result registers, `SCRAMB_EN`, and `NON_LIN_SCRAMB`.

## Control Flow
- No executable logic is defined here.
- The visible hardware flow is: set coarse bandwidth credits, configure split/range policy, then observe hit and regulator-result state as traffic passes through the interface router.
- Relative to full `RTR` blocks, this interface appears to collapse fine-grained arbitration into simpler credit-based gating.

## Dependencies
- Compile-time dependency is only on the preprocessor.
- Runtime consumers need field encodings and external knowledge of when interface-router reconfiguration is safe.
- Interpretation depends on surrounding TPC7 memory/interconnect architecture not defined in this file.

## Integration Points
- Integrates with TPC7 interface routing rather than the fuller per-direction router exposed for TPC3-TPC6.
- This difference is an integration signal by itself: software cannot assume every TPC router block exports the same knobs.
- TPC7 async events in `goya_async_events.h` for decode, queue, or kernel paths would likely use this block as part of traffic-path diagnosis when issues are near the interface boundary.

## Risks
- Code that assumes the `RTR` layout will break against `NRTR`; the missing directional arbitration registers are a material compatibility difference.
- Credit and range settings still influence correctness and throughput, so simplified layout does not reduce operational risk much.
- Scrambler/regulator controls remain low-level and potentially disruptive.
- The generated symbol `WPLIT_WR_TST_TOLEN` appears here too; wrappers must preserve exact names.

## Test/Build Signals
- Compile-time validation is only macro availability.
- Runtime validation should include credit-limit behavior, range-hit checks, and split timeout/error handling on real hardware.
- A useful regression test would explicitly confirm that software handles the `NRTR` variant separately from the `RTR` family.
