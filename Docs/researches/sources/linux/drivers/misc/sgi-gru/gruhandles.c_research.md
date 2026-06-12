# Research: sources/linux/drivers/misc/sgi-gru/gruhandles.c

## Purpose
Implements kernel-side MCS handle operations for GRU context configuration, TLB invalidation, and TLB fault-handle commands.

## Important APIs/Data Structures
Defines `mcs_op_statistics` and implements `cch_allocate()`, `cch_start()`, `cch_interrupt()`, `cch_deallocate()`, `cch_interrupt_sync()`, `tgh_invalidate()`, `tfh_write_only()`, `tfh_write_restart()`, `tfh_user_polling_mode()`, and `tfh_exception()`.

## Control Flow
Each operation fills opcode-specific fields, calls `start_instruction()` to set command/status bits last and flush the handle cache line, then either waits for completion or returns after starting asynchronous TFH commands. Completion polling checks handle status until inactive or exception and panics if the operation times out repeatedly.

## Dependencies
Depends on TSC timing, sync-core barriers, GRU handle layouts from `gruhandles.h`, cache flush helpers from `gru_instructions.h`, debug/stat options from GRU support code, and MCS operation enums defined outside this listed file.

## Integration Points
Used by context load/unload code, fault drop-in logic, and TLB purge paths. The stats array feeds GRU diagnostics when `OPT_STATS` is enabled.

## Risks
The timeout path calls `panic()` because non-completing GRU hardware is considered fatal. Command start ordering is critical; fields must be valid before command/status bits are visible to hardware. `tfh_write_restart()` and similar functions do not wait for completion, so callers must understand hardware ownership.

## Test/Build Signals
Runtime tests should observe successful CCH allocate/start/deallocate transitions, TGH invalidation completion, TFH write/restart behavior, and MCS statistics updates under `gru_options & OPT_STATS`.
