# Research: sources/linux/arch/x86/kernel/nmi_selftest.c

## Purpose
This file implements a small boot-time self-test for x86 NMI IPI delivery. It verifies that both remote and self-directed APIC NMI IPIs arrive and are claimed through the normal NMI registration path.

## Important APIs/Data Structures
The main entry point is `nmi_selftest()`. State lives in `nmi_ipi_mask`, `nmi_fail`, and the testcase counters. `nmi_unk_cb()` absorbs unexpected unknown NMIs, while `test_nmi_ipi_callback()` clears the target CPU bit when a local NMI handler runs.

## Control Flow
`nmi_selftest()` installs an unknown-NMI catcher, prints a banner, runs `remote_ipi()` and `local_ipi()` through `dotest()`, and unregisters the temporary handler. `test_nmi_ipi()` registers a local NMI handler, sends `NMI_VECTOR` with `__apic_send_IPI_mask()`, polls for up to one second for all bits to clear, and records `FAILURE` or `TIMEOUT` if delivery or registration fails.

## Dependencies
It depends on the APIC NMI vector, cpumask helpers, delay polling, and the exported handler registration APIs from `nmi.c`.

## Integration Points
This is a consumer of the NMI core rather than an infrastructure provider. Its result is only reported through boot log output, but it exercises the same `NMI_LOCAL` path used by production NMI clients.

## Risks
The test is polling-based and intentionally simple. A slow or unusual platform can look like a timeout even when NMI delivery eventually works. The file also assumes the temporary handler can be safely registered and removed during early boot.

## Test/Build Signals
The file itself is the test signal: success is logged as all testcases passing, while unexpected failures dump stack traces and explicitly disable confidence in NMI debugging.
