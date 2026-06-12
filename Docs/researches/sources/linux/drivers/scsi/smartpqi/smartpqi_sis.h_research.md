# Research: sources/linux/drivers/scsi/smartpqi/smartpqi_sis.h

## Purpose
This header exposes the SmartPQI SIS interface implemented by `smartpqi_sis.c` to the rest of the SmartPQI driver. It is the contract for controller readiness, capability discovery, SIS/PQI transition support, reset/shutdown helpers, scratch register access, and firmware logging/triage waits.

## Important APIs/Data Structures
The header declares functions operating on `struct pqi_ctrl_info`, including `sis_wait_for_ctrl_ready()`, `sis_wait_for_ctrl_ready_resume()`, `sis_is_firmware_running()`, `sis_get_ctrl_properties()`, `sis_get_pqi_capabilities()`, `sis_init_base_struct_addr()`, `sis_enable_msix()`, `sis_enable_intx()`, `sis_shutdown_ctrl()`, `sis_pqi_reset_quiesce()`, and `sis_reenable_sis_mode()`. It also exports `sis_ctrl_ready_timeout_secs` for the default readiness timeout.

## Control Flow
This file contains no executable flow, but it defines the call surface expected by probe, resume, reset, crashdump, and shutdown paths. Typical use is: wait for firmware readiness, verify SIS/PQI capabilities, initialize the base structure, enable interrupts, then use reset/quiesce or shutdown helpers as lifecycle events require.

## Dependencies
The declarations rely on SmartPQI types that must be visible before or alongside this header, especially `struct pqi_ctrl_info` and `enum pqi_ctrl_shutdown_reason`. It also relies on common kernel integer and boolean types through including translation units.

## Integration Points
The header is included by `smartpqi_sis.c` and by other SmartPQI driver files that need SIS operations. It separates SIS register protocol details from higher-level controller initialization and recovery code.

## Risks
Because the header does not include the type definitions it names, include ordering is important. Any change to exported function signatures must be synchronized with `smartpqi_sis.c` and SmartPQI callers. The externally mutable timeout variable can alter probe behavior globally.

## Test/Build Signals
Build failures here would usually be missing type visibility or prototype mismatch with `smartpqi_sis.c`. Runtime test signals are indirect: callers must successfully progress through controller readiness, capability discovery, reset quiesce, and logging/triage waits.
