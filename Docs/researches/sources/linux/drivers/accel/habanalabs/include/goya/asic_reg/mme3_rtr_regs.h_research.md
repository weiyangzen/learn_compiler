# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme3_rtr_regs.h

## Purpose
This auto-generated header defines the MMIO address map for the `MME3_RTR` hardware router block. It gives the Goya driver symbolic names for every register involved in MME3 routing policy, including arbitration, credits, split/rate shaping, address ranges, throttling, and scrambling.

## Important APIs/data structures
The file provides only `#define` constants.

- `mmMME3_RTR_HBW_RD_RQ_*`, `RD_RS_*`, `WR_RQ_*`, `WR_RS_*`: per-direction arbitration registers for the high-bandwidth fabric.
- `mmMME3_RTR_HBW_*_MAX` and `*_MAX_CREDIT`: limits for arbitration weights and outstanding credits.
- `mmMME3_RTR_LBW_*`: corresponding low-bandwidth path controls, including SRAM credits.
- `mmMME3_RTR_DBG_*`: debug arbitration configuration.
- `mmMME3_RTR_SPLIT_COEF_*`, `SPLIT_CFG`, `SPLIT_*TIMEOUT*`, `SPLIT_*SAT`: split and token-bucket style shaping parameters.
- `mmMME3_RTR_HBW_RANGE_*` and `LBW_RANGE_*`: range match masks and bases for traffic classification.
- `mmMME3_RTR_RGLTR`, `RGLTR_WR_RESULT`, `RGLTR_RD_RESULT`: throttling/regulation related controls and observations.
- `mmMME3_RTR_SCRAMB_EN`, `NON_LIN_SCRAMB`: data/address scrambling controls.

## Control flow
There is no executable logic in the header. Expected usage flow is:

1. Driver code selects this instance-specific header for MME3.
2. Initialization writes arbitration and credit defaults into HBW/LBW registers.
3. Advanced setup programs split coefficients and address range tables.
4. Runtime diagnostics may read hit/result registers to understand route selection or saturation.

## Dependencies
- Hardware support for the `MME3_RTR` register layout.
- Call-site code that converts these offsets into MMIO reads and writes.
- External knowledge of field encodings, because this file contains addresses only and no shift/mask definitions.

## Integration points
- Part of the Goya ASIC register interface used by the HabanaLabs accelerator driver.
- Sibling of `mme2_rtr_regs.h`, `mme4_rtr_regs.h`, `mme5_rtr_regs.h`, and `mme6_rtr_regs.h`; all share the same register schema with different base regions.
- Likely consumed wherever per-MME fabric/router tuning must differ by instance.

## Risks
- Auto-generated content means local edits are fragile and should not be treated as authoritative source changes.
- Wrong-instance inclusion can misdirect writes into the MME3 block instead of another router while still compiling cleanly.
- Lack of in-file field descriptions pushes semantic correctness into surrounding code and documentation.
- The generated symbol `mmMME3_RTR_WPLIT_WR_TST_TOLEN` appears typo-like but must be used exactly as emitted.

## Test/build signals
- Build success validates symbol availability only.
- Runtime validation comes from observing router behavior and reading diagnostic registers such as `HBW_RANGE_HIT`, `LBW_RANGE_HIT`, and `RGLTR_*_RESULT`.
- The monotonically spaced offsets and one-to-one alignment with other RTR instance headers are strong generation-consistency signals.
