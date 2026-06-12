# Research: sources/linux/arch/s390/appldata/appldata_mem.c

## Purpose
This module collects memory-management statistics for the s390 appldata monitor stream and publishes them through the shared appldata framework.

## Important APIs/Data Structures
The wire-format record is `struct appldata_mem_data`, which contains timestamps, sync counters, paging/swap counters, RAM/swap totals, cache/buffer data, and allocation/fault counts. The module’s public-facing integration point is the static `struct appldata_ops ops`.

## Control Flow
`appldata_mem_init()` allocates a zeroed record buffer and registers `ops` with the base framework. When the appldata timer/workqueue invokes `appldata_get_mem_data()`, it increments `sync_count_1`, gathers VM event counters with `all_vm_events()`, reads memory totals with `si_meminfo()` and `si_swapinfo()`, converts page counts to kilobytes with `P2K`, fills the record, timestamps it with `get_tod_clock()`, and increments `sync_count_2`. Exit unregisters the collector and frees the buffer.

## Dependencies
It depends on the appldata base APIs, VM event accounting, sysinfo/swapinfo helpers, node page-state accounting, and TOD clock access.

## Integration Points
The module plugs into `appldata_base.c` through `appldata_register_ops()` and produces the `APPLDATA_RECORD_MEM_ID` record consumed by z/VM monitor tooling.

## Risks
The comments explicitly note that the binary record layout is externally consumed and version sensitive. Any field changes would require coordinated modification-level updates. The dual sync counters are the built-in mechanism for readers to detect torn updates during collection.

## Test/Build Signals
Successful module registration, presence of the corresponding appldata control entry, and changing memory statistics in the generated record are the runtime signals. The module also depends on `VM_EVENT_COUNTERS`, which is the main build gate.
