# Research: sources/linux/arch/powerpc/include/asm/dtl.h

## Purpose
Describes the dispatch trace log buffer format and allocation/registration hooks used on shared-processor PowerPC systems.

## Important APIs/data structures
`struct dtl_entry` matches one hypervisor dispatch-log record. Constants `DISPATCH_LOG_BYTES`, `N_DISPATCH_LOG`, and `DTL_LOG_*` describe buffer sizing and event masks. Globals `dtl_cache` and `dtl_access_lock` and functions `register_dtl_buffer()` and `alloc_dtl_buffers()` manage buffers.

## Control flow
Platform code allocates per-CPU DTL buffers, registers them with firmware/hypervisor, and later consumers read `dtl_entry` records using the documented layout and event masks.

## Dependencies
Depends on `linux/rwsem.h` and `asm/lppaca.h`.

## Integration points
Used by SPLPAR/shared-processor accounting and tracing paths that consume hypervisor dispatch history.

## Risks
The entry layout is a binary contract with firmware. Any mismatch would corrupt dispatch accounting or trace interpretation.

## Test/build signals
Build signals are successful inclusion by pSeries accounting/tracing code. Runtime confidence comes from valid dispatch-log capture and stolen-time/accounting features that rely on DTL data.
