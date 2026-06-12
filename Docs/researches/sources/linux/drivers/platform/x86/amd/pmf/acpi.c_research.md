# Research: sources/linux/drivers/platform/x86/amd/pmf/acpi.c

## Purpose
`acpi.c` implements the PMF firmware interface through ACPI methods `APMF` and `APTS`. It verifies capabilities, fetches policy defaults and SBIOS requests, sends heartbeat and fan/slider notifications, installs ACPI notify handlers, and queues custom BIOS inputs for Smart PC policy evaluation.

## Important APIs/Data Structures
Important helpers are `apmf_if_call()`, `apmf_if_call_store_buffer()`, `apts_if_call_store_buffer()`, `is_apmf_func_supported()`, `apmf_install_handler()`, `apmf_acpi_init()`, and `apmf_acpi_deinit()`. Structures used include APMF verify/system/request buffers, APTS granular outputs, heartbeat v2 payloads, and Smart PC update payloads.

## Control Flow
Initialization calls `APMF` verify-interface to set supported functions, notification mask, and PMF interface version, then reads system parameters and starts v1 heartbeat work if configured. Notify handling has two tracks: Auto Mode/CQL/AMT events use `apmf_event_handler()`, while Smart PC custom BIOS inputs use version-specific handlers that fetch v1/v2 SBIOS request buffers and push entries into a ring buffer. Install/remove functions register and unregister ACPI notify handlers based on feature support.

## Dependencies
The file depends on ACPI object evaluation, ACPI notify handlers, cleanup mutex guards, circular-buffer macros, and PMF shared structures and feature callbacks.

## Integration Points
It feeds Auto Mode enablement, CQL events, Smart PC custom BIOS inputs, fan index updates, OS power-slider updates, dynamic slider defaults, static slider defaults, and SBIOS heartbeats to the rest of PMF.

## Risks
Firmware buffer size validation is critical; incorrect ACPI table sizes return errors. APMF function support is bit-indexed as function `n` stored at bit `n-1`, so off-by-one errors would misgate features. Multiple notify handlers can be installed on the same ACPI handle for different PMF versions/features.

## Test/Build Signals
Runtime validation should exercise APMF verify/system calls, each supported getter, heartbeat scheduling and v2 events, notify installation/removal, Auto Mode AMT/CQL notifications, custom BIOS input ring-buffer behavior, and invalid firmware buffer handling.
