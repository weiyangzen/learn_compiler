# Research: sources/linux/lib/dim/dim.c

## Purpose
This file provides generic helper routines for the Dynamic Interrupt Moderation state machine. It contains common movement, parking, and statistics calculation code shared by networking and RDMA DIM users.

## Important APIs/Data Structures
Exported APIs are `dim_on_top()`, `dim_turn()`, `dim_park_on_top()`, `dim_park_tired()`, and `dim_calc_stats()`. The functions operate on `struct dim`, `struct dim_sample`, and `struct dim_stats`, including fields such as `tune_state`, `profile_ix`, step counters, packet/byte/event/completion counters, and calculated rates.

## Control Flow
`dim_on_top()` evaluates whether recent movement indicates a local optimum. `dim_turn()` reverses direction and resets the opposite step counter. The park helpers reset movement counters and set parking states. `dim_calc_stats()` computes elapsed microseconds between samples, handles counter wrap through `BIT_GAP`, derives packet, byte, event, and completion rates per millisecond, and computes completion-per-event ratio.

## Dependencies
The file depends on `<linux/dim.h>` for state definitions, constants, sample helpers, and math macros.

## Integration Points
`net_dim.c` and `rdma_dim.c` use these helpers to implement domain-specific tuning decisions. Exported symbols allow DIM-capable drivers or modules to share the common logic.

## Risks
A zero time delta returns false and prevents decision updates. Rate calculations use 32-bit deltas for time and counters, so sampling intervals must remain within expected wrap assumptions. Incorrect parking or turning logic can cause profile oscillation or stale moderation settings.

## Test/Build Signals
Signals include DIM library builds, unit-style tests for direction transitions, counter wrap tests, zero-delta handling, and net/RDMA DIM behavior tests under changing traffic rates.
