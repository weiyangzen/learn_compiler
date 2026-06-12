# Research: sources/linux/drivers/media/platform/qcom/venus/dbgfs.h

## Purpose
This header declares the Venus debugfs lifecycle and provides a fault-injection helper used by core interrupt handling.

## Important APIs/Data Structures
It declares `venus_dbgfs_init()` and `venus_dbgfs_deinit()`. Under `CONFIG_FAULT_INJECTION`, it exposes `venus_ssr_attr` and defines `venus_fault_inject_ssr()` to call `should_fail()`. Without fault injection, the helper is an inline false-returning stub.

## Control Flow
There is only inline conditional behavior: callers can invoke `venus_fault_inject_ssr()` unconditionally and receive active fault-injection decisions only when the kernel option is enabled.

## Dependencies
The header includes Linux fault-injection definitions and forward-declares `struct venus_core`.

## Integration Points
`core.c` uses `venus_fault_inject_ssr()` after HFI IRQ-thread handling to optionally trigger SSR. `dbgfs.c` defines the backing debugfs entries and lifecycle functions.

## Risks
The helper hides build-time behavior changes behind a stable call site, so SSR test coverage may be accidentally absent in non-fault-injection builds. The header includes fault-injection APIs even when only lifecycle declarations are needed.

## Test/Build Signals
Build signals are successful compilation with and without `CONFIG_FAULT_INJECTION`. Runtime signals are either no SSR injection in normal builds or controllable SSR injection through debugfs when enabled.
