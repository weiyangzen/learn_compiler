# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-scd.h

## Purpose
`iwl-scd.h` provides inline helpers for programming the legacy TX scheduler (SCD) registers. It wraps queue chaining, aggregation selection, FIFO activation, queue active state, and per-queue pointer/status register address calculation.

## Important APIs/Data Structures
- Queue mode helpers: `iwl_scd_txq_set_chain()`, `iwl_scd_txq_enable_agg()`, `iwl_scd_txq_disable_agg()`, and `iwl_scd_disable_agg()`.
- FIFO helpers: `iwl_scd_activate_fifos()`, `iwl_scd_deactivate_fifos()`, and `iwl_scd_enable_set_active()`.
- Address helpers: `SCD_QUEUE_WRPTR()`, `SCD_QUEUE_RDPTR()`, and `SCD_QUEUE_STATUS_BITS()`.
- `iwl_scd_txq_set_inactive()` writes inactive state while enabling SCD active-state control.

## Control Flow
All functions are inline register writes or address computations. Queue ids below 20 use one register block; queues 20-31 use extended offsets and warn if ids exceed 31.

## Dependencies
It depends on `iwl-trans.h` for `IWL_MASK()`, `iwl-io.h` for PRPH accessors, and `iwl-prph.h` for SCD register constants.

## Integration Points
PCIe TX queue setup/teardown uses these helpers to configure scheduler state for command, AC, and aggregation queues. They are part of the lower-level transport path below op-mode queue allocation decisions.

## Risks
These helpers directly affect TX scheduling. Wrong queue id, aggregation bit, FIFO mask, or active-state write can stall queues or misroute traffic. `iwl_scd_disable_agg()` calls `iwl_set_bits_prph()` with mask zero, which is effectively a no-op; callers must understand whether broader aggregation clearing is handled elsewhere.

## Test/Build Signals
Build validates inline users. Runtime signals include successful queue enable/disable, aggregation traffic, no stuck TX queue watchdogs, and no warnings from out-of-range queue address helpers.
