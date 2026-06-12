# Research: sources/linux/drivers/acpi/acpica/hwgpe.c

## Purpose
Provides low-level read/write, enable, disable, clear, and aggregate-status support for General Purpose Events (GPEs). It is the hardware-facing half of ACPICA’s GPE event subsystem.

## Important APIs/Data Structures
- Primitive accessors: `acpi_hw_gpe_read`, `acpi_hw_gpe_write`, `acpi_hw_get_gpe_register_bit`, `acpi_hw_low_set_gpe`, `acpi_hw_clear_gpe`, `acpi_hw_get_gpe_status`.
- Block walkers: `acpi_hw_disable_gpe_block`, `acpi_hw_clear_gpe_block`, `acpi_hw_enable_runtime_gpe_block`, and the local `acpi_hw_enable_wakeup_gpe_block`.
- Global operations: `acpi_hw_disable_all_gpes`, `acpi_hw_enable_all_runtime_gpes`, `acpi_hw_enable_all_wakeup_gpes`, `acpi_hw_check_all_gpes`.
- Core data structures are `struct acpi_gpe_address`, `struct acpi_gpe_event_info`, `struct acpi_gpe_register_info`, `struct acpi_gpe_block_info`, and `struct acpi_gpe_xrupt_info`.

## Control Flow
Register accessors choose memory or IO access based on `space_id`, with an optional logical-address shortcut under `ACPI_GPE_USE_LOGICAL_ADDRESSES`. `acpi_hw_low_set_gpe` reads the current enable byte, sets or clears the relevant bit based on the requested action, and writes it back unless the event is runtime-masked. Status queries combine static metadata (`enable_for_run`, `enable_for_wake`, `mask_for_run`, dispatch type) with live reads of enable and status registers to build an `acpi_event_status` bitmask. Block-level helpers iterate register arrays to zero enable bytes, clear all status bits, or enable only runtime or wake-enabled masks. Global functions walk the entire GPE list through `acpi_ev_walk_gpe_list`. `acpi_hw_check_all_gpes` captures one skip target under the global GPE lock, then scans all blocks and reports whether any enabled status bit other than the skipped one is set.

## Dependencies
Includes `accommon.h` and `acevents.h`. It relies on OS port/memory access, ACPICA GPE list walkers, event-info lookup, and a global GPE lock. The whole file is compiled only when `!ACPI_REDUCED_HARDWARE`.

## Integration Points
This file is used by ACPICA event management, SCI handling, and wake/runtime GPE configuration. Higher-level event code computes masks and dispatch state; this file performs the concrete hardware reads and writes.

## Risks
GPE state is split between software masks and live hardware register bits, so keeping them coherent is the main risk. `acpi_hw_low_set_gpe` intentionally refuses conditional enable when the software enable mask does not already allow the bit. The skip logic in `acpi_hw_check_all_gpes` is lock-sensitive because it snapshots register/mask metadata before the full scan.

## Test/Build Signals
Build-time variability comes from `!ACPI_REDUCED_HARDWARE` and optional logical-address mode. Runtime signals include explicit invalid-action errors and live status aggregation through `acpi_event_status` flags. Useful coverage would include single-GPE enable/disable/clear, runtime versus wake masks, aggregate block enable/clear, and `check_all_gpes` with and without a skipped event.
