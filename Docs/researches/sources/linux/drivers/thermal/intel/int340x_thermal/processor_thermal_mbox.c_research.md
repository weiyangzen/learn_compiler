# Research: sources/linux/drivers/thermal/intel/int340x_thermal/processor_thermal_mbox.c

## Purpose
This file implements the shared processor thermal mailbox MMIO interface used by workload type request/hint and power-floor features. It serializes mailbox commands and provides read, write, and interrupt-configuration helpers.

## Important APIs/Data Structures
The mailbox uses data offset `0x5810`, interface offset `0x5818`, busy bit 31, and a retry loop. Exported APIs are `processor_thermal_send_mbox_read_cmd()`, `processor_thermal_send_mbox_write_cmd()`, and `processor_thermal_mbox_interrupt_config()`. A global `mbox_lock` serializes access.

## Control Flow
Read and write helpers first poll until the mailbox is not busy. Writes store payload data, then write busy bit plus command ID. Reads write busy bit plus command ID, wait again, and read either 32-bit workload response data or a 64-bit response for other commands. Interrupt configuration reads Camarillo interrupt configuration, optionally updates the time-window field, sets or clears the requested enable bit, and writes the modified value back.

## Dependencies
The file depends on a PCI device whose driver data is a `proc_thermal_device` with valid `mmio_base`. It also depends on command IDs and bit definitions from `processor_thermal_device.h`.

## Integration Points
Workload request, workload hint, RFIM, and power floor modules call these exported helpers. The newer processor thermal PCI driver provides the MMIO mapping and interrupt path that make those commands useful.

## Risks
The ready loop is tight and has no delay between retries. The helper returns `-EBUSY` after exhausting retries, so mailbox users must tolerate feature absence or transient busy failures. Command response width is special-cased for workload-type read.

## Test/Build Signals
Build signals are namespace exports in `INT340X_THERMAL`. Runtime validation includes successful mailbox reads during workload request setup, successful interrupt enable/disable for workload hints and power floor, and clean `-EBUSY` handling when firmware does not respond.
