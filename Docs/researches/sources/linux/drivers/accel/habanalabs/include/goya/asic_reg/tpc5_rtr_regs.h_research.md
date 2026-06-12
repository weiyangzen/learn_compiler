# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_rtr_regs.h

## Purpose
- Auto-generated register map for the `TPC5_RTR` routing block.
- Captures the programmable arbitration and address-steering controls for TPC5 memory/debug traffic.

## Important APIs/Data Structures
- Exports 150 `#define mmTPC5_RTR_*` constants.
- `HBW_*` and `LBW_*` request/response arbitration families exist for all five directions: east, west, north, south, and local.
- Debug routing has its own arbitration registers and maxima.
- Traffic splitting is controlled by coefficient arrays, split configuration, read/write saturation, token reset, and timeout registers.
- Address steering uses high-bandwidth low/high mask/base arrays and low-bandwidth mask/base arrays.
- Fabric-specific controls include regulator result registers plus scrambling controls.

## Control Flow
- The file itself has no procedural logic.
- Software can tune arbitration, define split policy, install range maps, then inspect hit/result state as traffic flows through the router.
- Request and response separation allows asymmetric tuning for congestion or latency problems.

## Dependencies
- Compile-time dependency is only on preprocessor inclusion.
- Runtime use depends on code that knows valid bit patterns and safe update timing.
- The router operates alongside TPC5 queue and config blocks but does not directly encode those relationships.

## Integration Points
- Integrates with TPC5 data movement between compute, local resources, and broader Goya memory fabrics.
- The router is a likely debug target when TPC5 decode, queue, or kernel error events in `goya_async_events.h` imply access-path problems.
- Range-table naming indicates dependence on the device address plan that also includes host, SRAM, and DRAM regions described in `goya.h`.

## Risks
- Arbitration or split tuning mistakes can degrade throughput or cause unfairness without obvious first-failure signals.
- Range-mask programming errors can send transactions to the wrong destination class.
- Scramble and regulator controls are sensitive low-level knobs that should not be modified casually.
- Consumers must use generated symbols exactly, including unusual spellings, to avoid integration drift.

## Test/Build Signals
- Build-time validation is limited to successful preprocessing and macro resolution.
- Hardware validation should stress multiple traffic classes and confirm expected range-hit and timeout behavior.
- Likely regression signals are runtime stalls or bad routing decisions rather than source-level test failures.
