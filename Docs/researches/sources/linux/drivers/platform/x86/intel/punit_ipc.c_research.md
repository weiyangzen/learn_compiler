# Research: sources/linux/drivers/platform/x86/intel/punit_ipc.c

## Purpose
Provides the Intel P-Unit mailbox IPC platform driver and exports `intel_punit_ipc_command()` for power-management clients that need firmware mailbox transactions.

## Important APIs/Data Structures
`IPC_DEV` stores device pointer, lock, optional IRQ, completion, and MMIO bases indexed by IPC type and data/interface register class. `intel_punit_ipc_command()` is the exported command API. Register helpers read/write status, command, and low/high data dwords.

## Control Flow
Probe allocates the singleton `punit_ipcdev`, optionally requests an IRQ, maps required BIOS IPC resources and optional ISP/GT resources, initializes locking and completion state, and registers through `fs_initcall`. A command locks the device, writes input data, formats the interface register with command and parameters, waits for interrupt completion or polls `CMD_RUN`, checks firmware error code, reads output data, and unlocks.

## Dependencies
Uses ACPI platform matching (`INT34D4`), platform MMIO resources, optional IRQs, completions, mutexes, delay polling, and `asm/intel_punit_ipc.h` command/type definitions.

## Integration Points
Other modules call `intel_punit_ipc_command()` after early init. The legacy Intel telemetry platform driver depends on `INTEL_PUNIT_IPC` for IOSS telemetry transactions.

## Risks
The exported API dereferences the global singleton without a readiness check, so callers depend on init/probe ordering. Optional IPC types can have missing BARs but command paths do not validate per-type bases. Timeout and firmware error codes collapse to `-ETIMEDOUT` or `-EIO`.

## Test/Build Signals
Build requires ACPI/platform driver support and the P-Unit IPC header. Runtime signals include the warning for polling mode, IRQ request failures, `IPC timed out`, and `IPC failed: <reason>` logs.
