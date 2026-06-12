# Research: sources/linux/drivers/remoteproc/st_slim_rproc.c

## Purpose
This file provides a reusable remoteproc wrapper for ST SLIM cores. It is not a standalone platform driver; it exports allocation and release helpers for other drivers whose IP embeds a SLIM core.

## Important APIs/Data Structures
Exports are `st_slim_rproc_alloc()` and `st_slim_rproc_put()`. The private runtime object is `struct st_slim_rproc` from the public ST SLIM remoteproc header, containing the `struct rproc`, memory windows, clocks, and SLIM/peripheral register mappings. `slim_rproc_ops` provides start, stop, `da_to_va`, ELF get-boot, load, and sanity callbacks.

## Control Flow
`st_slim_rproc_alloc()` validates firmware name and compatible string, allocates a remoteproc, maps DMEM/IMEM, maps `slimcore` and `peripherals` registers, obtains/enables clocks, registers the remoteproc, and returns the wrapper. Start programs SLIM control registers: reset and gate CPU pipeline, disable STBus sync, enable pipeline clock, clear and mask mailbox-like interrupt/command registers, run the CPU, then logs firmware and hardware revisions. Stop masks channels, gates the pipeline clock, clears run enable, and warns if the core remains enabled. `da_to_va` matches a firmware device address exactly to one of the mapped memory bus addresses and returns its CPU mapping.

## Dependencies
The file depends on clock APIs, platform resource lookup, OF compatible checks, MMIO accessors, remoteproc core, and the ST SLIM public header for constants/structure definitions.

## Integration Points
Consumer drivers call `st_slim_rproc_alloc()` during their probe and `st_slim_rproc_put()` during teardown. The remoteproc core uses the provided ops for firmware loading and lifecycle. Firmware segments must target the exact mapped IMEM/DMEM bus addresses for `slim_rproc_da_to_va()` to resolve them.

## Risks
Address translation only matches `da == bus_addr` and `len <= size`; it does not support offsets inside a memory window. This is stricter than many remoteproc mappings and can reject otherwise valid segment addresses. Clock acquisition stops at the first non-defer error, so missing optional clocks are treated as the end of the clock list. The exported put path disables clocks before `rproc_del()`, so consumers must not call it while other users still expect the processor to be active.

## Test/Build Signals
Build signals are exported symbols and successful linkage against the ST SLIM public header. Runtime signals include remoteproc registration, firmware/hardware revision log on start, "slim stopped" debug output, and warnings if SLIM fails to disable.
