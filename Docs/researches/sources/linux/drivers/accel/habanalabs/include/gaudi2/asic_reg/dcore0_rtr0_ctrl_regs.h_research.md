# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_rtr0_ctrl_regs.h

## Purpose
This header maps the primary control register block for router `RTR0` in DCORE0. It combines memory-map selection, read/write rate limiting, SRAM tuning, latency/token tables, bank IDs, memory IDs, watchdog fields, and reduction counters.

## Important APIs/Data Structures
The file exports 134 register addresses from 0x4140100 through 0x4140BC4. Early registers set memory-map and top-level rate-limit policy; the bulk of the file is made of indexed `RGL_SRAM_*` and `RGL_MEM_*` tables for expected latency, tokens, bank IDs, memory IDs, watchdog timers, and decrement tokens.

## Control Flow
The implied flow is router bring-up and tuning. Software selects memory topology, establishes read/write pacing, then fills the regular indexed tables that control how the router budgets latency and tokens for SRAM or memory paths.

## Dependencies
No compile-time dependencies exist. At the subsystem level this header pairs naturally with the router range-register headers that enforce shared/private and HBW/LBW access ranges on the same block.

## Integration Points
Its strongest listed integration points are `dcore0_rtr0_mstr_if_rr_shrd_hbw_regs.h`, `dcore0_rtr0_mstr_if_rr_shrd_lbw_regs.h`, `dcore0_rtr0_mstr_if_rr_prvt_hbw_regs.h`, and `dcore0_rtr0_mstr_if_rr_prvt_lbw_regs.h`.

## Risks
This block is table-heavy and sensitive to ordering. Bad token or latency values can create hard-to-debug throughput collapse, while incorrect memory-map settings can route traffic to the wrong fabric path.

## Test/Build Signals
Runtime signals are bandwidth and latency characterization, plus register readback across the indexed tables. Build signals are limited to macro resolution.

