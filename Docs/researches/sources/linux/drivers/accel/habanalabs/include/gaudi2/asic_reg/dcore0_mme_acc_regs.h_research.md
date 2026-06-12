# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_acc_regs.h

## Purpose
This header maps `DCORE0_MME_ACC`, an `ACC`-prototype block associated with the DCORE0 MME. The register names indicate writeback channel control, AXI/cache/protection settings, LFSR-based test or scrambling controls, clock-gating, end-to-end credits, interrupt state, and write-AXI aggregation telemetry.

## Important APIs/data structures
- Writeback/AXI controls: `mmDCORE0_MME_ACC_WBC0_AXI`, `WBC1_AXI`, `WBC0_RL`, `WBC1_RL`, `WBC_STALL`, `AWCACHE`, `AWPROT`, `WBC_SRC_BP`, `WBC_INFLIGHTS`.
- LFSR/test knobs: `AP_LFSR_POLY`, `AP_LFSR_SEED_WDATA`, `AP_LFSR_SEED_SEL`, `AP_LFSR_SEED_RDATA`, `AP_LFSR_CLOSE_CGATE_DLY`.
- Power/clocking: `CLK_GATE_EN`, `HBW_CLK_ENABLER_DIS`.
- Credits and interrupts: `E2E_CRDT_TOP0`, `E2E_CRDT_TOP1`, `INTR_CAUSE`, `INTR_MASK`, `INTR_CLEAR`.
- Aggregation/BIST telemetry: `WR_AXI_AGG_COUT0`, `WR_AXI_AGG_COUT1`, `BIST`, `WR_AXI_AGG_2P_BVALID`.
- Address span: `0x40F8000` through `0x40F8060`, 25 registers.

## Control flow
Probable runtime usage:
1. Configure writeback-channel AXI behavior and cache/protection policy.
2. Tune clock-gating, source backpressure, and end-to-end credits.
3. Observe interrupt causes and aggregation counters while MME traffic runs.
4. Use LFSR/BIST-related registers for bring-up or hardware diagnostics.

## Dependencies
- No mask header is in the listed subset, so field semantics beyond names are external.
- Integrated with MME control or performance/debug code elsewhere in the habanalabs driver.

## Integration points
- MME writeback and AXI-path tuning.
- MME interrupt handling and debug.
- Hardware test/bring-up paths using BIST or LFSR state.

## Risks
- Several names suggest test or low-level fabric behavior; these should not be changed from generic runtime code without hardware guidance.
- Lack of companion bitfield definitions in-scope means this file is best consumed through wrappers, not raw literals.

## Test/build signals
- Build signal: macro-only header.
- Runtime signal: stable MME writeback behavior, sensible interrupt handling, and expected aggregation counters.
