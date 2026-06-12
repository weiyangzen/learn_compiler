# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc_pll_regs.h

## Purpose
- Auto-generated register map for the shared `TPC_PLL` block.
- Describes the low-level clock-generation and distribution controls used to derive TPC clocks on Goya.

## Important APIs/Data Structures
- Exports 41 `#define mmTPC_PLL_*` constants.
- Core PLL parameter registers include `NR`, `NF`, `OD`, `NB`, and `CFG`.
- Stability and lock behavior are exposed through `LOSE_MASK`, `LOCK_INTR`, `LOCK_BYPASS`, `DATA_CHNG`, `RST`, and `SLIP_WD_CNTR`.
- Divider programming is split across `DIV_FACTOR_0..3`, corresponding `DIV_FACTOR_CMD_0..3`, selector registers `DIV_SEL_0..3`, enable registers `DIV_EN_0..3`, and busy indicators `DIV_FACTOR_BUSY_0..3`.
- Clock gating/relaxation controls include `CLK_GATER` and `CLK_RLX_0..3`.
- Frequency measurement/health monitoring is exposed through `REF_CNTR_PERIOD`, low/high thresholds, `PLL_NOT_STABLE`, and `FREQ_CALC_EN`.

## Control Flow
- The header contains no code, but the register groupings imply a careful hardware sequence.
- Software would program base PLL factors, request divider changes, wait for busy indicators and lock/stability signals, then enable or gate downstream clocks.
- Reference-counter and threshold registers suggest an additional monitoring loop for drift or instability after configuration.

## Dependencies
- Compile-time dependency is only on inclusion.
- Runtime use depends on external MMIO helpers plus strict sequencing logic that is not present here.
- This block is related to PLL async events in `goya_async_events.h`, which provide the observable fault/notification side of clock management.

## Integration Points
- Integrates with TPC-wide power/clock bring-up, reset, and fault-handling paths.
- `GOYA_ASYNC_EVENT_ID_PLL0` through `GOYA_ASYNC_EVENT_ID_PLL6` in `goya_async_events.h` indicate the device has multiple PLL-related async sources, of which this TPC PLL map is one relevant control plane.
- The clocking state here indirectly affects every TPC config, queue, and routing block because they all depend on valid clocks.

## Risks
- PLL programming is high risk: incorrect factors, divider sequencing, or bypass/reset handling can destabilize entire compute blocks.
- Busy/lock/stability registers imply asynchronous state transitions; polling or timeout logic elsewhere must be conservative.
- Gating and relaxation controls can create intermittent failures if changed while dependent blocks are active.
- Since only addresses are defined here, surrounding code must source all field values and sequencing rules from elsewhere without drift.

## Test/Build Signals
- Build-time signal is simply that the constants are available to clock-control code.
- Runtime validation should include lock acquisition, divider update, frequency-monitor threshold behavior, and async-event/error handling on hardware.
- There are no unit-test hooks in the file; meaningful coverage is board-level or silicon-level bring-up/testing.
