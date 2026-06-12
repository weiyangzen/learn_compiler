# Research: sources/linux/arch/powerpc/platforms/pseries/dtl.c

## Purpose
This file exposes the pSeries Dispatch Trace Log. It can either feed virtual CPU accounting with dispatch/preemption data or provide a debugfs-readable per-CPU ring buffer of hypervisor dispatch events on shared-processor LPAR systems.

## Important APIs/data structures
Under `CONFIG_DTL`, `struct dtl` holds per-CPU buffer metadata and `struct dtl_ring` tracks ring-buffer write state for the native VCPU accounting path. `dtl_enable()`/`dtl_disable()` allocate and register buffers, `dtl_file_read()` exposes them to user space, and `dtl_init()` creates debugfs files. Outside the debugfs portion, `scan_dispatch_log()`, `pseries_accumulate_stolen_time()`, and `pseries_calculate_stolen_time()` account stolen time from dispatch log entries.

## Control flow
If debugfs support is built, `dtl_init()` verifies SPLPAR firmware support, creates a `dtl` debugfs directory plus per-CPU files, and initializes per-CPU state. Opening a file enables logging for that CPU, either by registering a DTL buffer directly with firmware or by hooking a consumer into the native virtual CPU accounting path. Reads snapshot the current write index, clamp for wraparound, and copy whole `struct dtl_entry` records to user space. Independently, when native virtual CPU accounting is enabled, stolen-time accounting scans the dispatch log on user/kernel transitions and accumulates enqueue plus ready-to-enqueue delays.

## Dependencies
The file depends on SPLPAR firmware support, LPPACA fields, DTL registration helpers, debugfs, per-CPU state, and optional native virtual CPU accounting support.

## Integration points
The VCPU accounting core can install `dtl_consumer` behavior, and the generic powerpc time-accounting path calls the stolen-time functions. Debugfs userspace tooling can simultaneously inspect logs if the configuration permits.

## Risks
Only one debugfs reader per CPU is allowed, and access is serialized with `dtl_access_lock`, so tooling must tolerate `-EBUSY`. Buffer overflow is explicitly handled by dropping old entries, which can lose visibility into bursts. The code relies on careful ordering between firmware-updated indices and software ring state, making memory barriers and LPPACA semantics critical.

## Test/build signals
`machine_arch_initcall(pseries, dtl_init)` activates debugfs support when `CONFIG_DTL` is enabled. Runtime signals include `/sys/kernel/debug/powerpc/dtl/` files, non-empty dispatch log reads on SPLPAR systems, and plausible stolen-time accounting under load. `CONFIG_VIRT_CPU_ACCOUNTING_NATIVE` materially changes the active code path.
