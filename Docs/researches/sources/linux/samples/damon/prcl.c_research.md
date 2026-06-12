# Research: sources/linux/samples/damon/prcl.c

## Purpose

DAMON proactive reclamation sample for a target process, paging out virtual memory regions that have not been accessed for the configured age.

## Important APIs and Data Structures

Uses `target_pid` and `enabled` module parameters, `damon_new_ctx()`, `DAMON_OPS_VADDR`, `find_get_pid()`, `damon_new_scheme()` with `DAMOS_PAGEOUT`, and repeating `damon_call_control` callback.

## Control Flow

Enable or module init creates a DAMON context, attaches one target PID, installs a pageout scheme for zero-access old regions, starts DAMON, and registers a repeated callback that prints working-set size. Disable stops and destroys the context.

## Dependencies

Depends on DAMON virtual-address operations, PID lookup/reference handling, DAMOS pageout, module parameter callbacks, and kernel logging.

## Integration Points

Built via `CONFIG_SAMPLE_DAMON_PRCL`; it is a sample policy module layered on DAMON for access-aware reclamation of a process address space.

## Risks

A stale or invalid PID prevents startup; the PID reference is not explicitly put in the visible stop path; pageout can degrade the target workload; failed `damon_start()` leaves context lifetime worth checking.

## Test and Build Signals

Build with DAMON and DAMON_VADDR. Runtime signals are enabling with a valid PID, repeated `wss:` logs, observable pageout behavior, and clean disable/unload without DAMON warnings.
