# Research: sources/linux/samples/damon/wsse.c

## Purpose

DAMON working-set-size estimation sample that monitors a target process and prints the size of regions with observed accesses.

## Important APIs and Data Structures

Uses `target_pid` and `enabled` module parameters, DAMON VADDR context and target APIs, `damon_call_control` with `.repeat = true`, and region iteration helpers.

## Control Flow

When enabled, the module creates a DAMON context, selects virtual-address monitoring, attaches the requested PID, starts DAMON, and registers a repeated callback. The callback sums accessed regions for each target and logs `wss`. Disable stops and destroys the context.

## Dependencies

Depends on DAMON core/VADDR operations, PID lookup, module parameter callbacks, and kernel logging.

## Integration Points

Selected by `CONFIG_SAMPLE_DAMON_WSSE`; demonstrates how a small module can consume DAMON observations without adding a DAMOS action scheme.

## Risks

Invalid target PID returns an error; repeated callbacks run in DAMON context and should remain lightweight; context and PID lifetime handling must match DAMON expectations.

## Test and Build Signals

Build with DAMON and DAMON_VADDR. Runtime signals are successful enable, periodic `wss:` logs that change with workload memory access, and clean stop/unload.
