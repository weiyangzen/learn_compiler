# Research: sources/linux/drivers/hwtracing/stm/ftrace.c

## Purpose
This file implements an STM source that exports kernel ftrace records to a linked STM device.

## Important APIs/data structures
`struct stm_ftrace` embeds `struct stm_source_data` and `struct trace_export`. The source is named `ftrace` and its channel count is set to the next power of two covering possible CPUs.

## Control flow
Module init computes channel count and registers the STM source. Link initializes a `trace_export` with function, event, and marker flags and registers it with ftrace. The ftrace write callback uses the current CPU as the channel offset and forwards the raw buffer with `stm_source_write()`. Unlink unregisters the ftrace export; exit unregisters the source.

## Dependencies
The file depends on STM source APIs, Linux tracing export APIs, and CPU count helpers.

## Integration points
When linked through STM core, ftrace data flows into the configured STM protocol. `p_sys-t.c` has special handling for `STM_FTRACE` source type to encode ftrace records as SyS-T SBD messages.

## Risks
The write callback runs with preemption disabled, so downstream write paths must be suitable for notrace/low-overhead contexts. CPU-indexed channels require the allocated STM output width to cover all possible CPUs.

## Test/build signals
Build requires `CONFIG_STM_SOURCE_FTRACE` and `TRACING`. Runtime signals include successful source registration, ftrace export registration on link, and trace records visible through the STM transport.
