# Research: sources/linux/drivers/acpi/acpica/dbcmds.c

## Purpose
`dbcmds.c` implements miscellaneous AML debugger commands that do not fit cleanly into parsing, display, or execution modules. It covers namespace-node conversion, sleep-state simulation, table listing/unload, notify injection, `_OSI` interface management, resource-template display and round-trip testing, interrupt/GPE/SCI simulation, and trace control.

## Important APIs/Data Structures
- `acpi_db_convert_to_node` resolves debugger input either as a hexadecimal namespace-node pointer or as a namestring via `acpi_db_local_ns_lookup`.
- `acpi_db_sleep` and `acpi_db_do_one_sleep_state` drive the ACPI sleep/wake interface sequence.
- `acpi_db_display_table_info` walks `acpi_gbl_root_table_list` and prints table flags/header data after `acpi_tb_validate_table`.
- `acpi_db_unload_acpi_table` unloads the parent table owning a namespace object via `acpi_unload_parent_table`.
- `acpi_db_send_notify` validates notify-eligible node types and queues notifications with `acpi_ev_queue_notify_request`.
- `acpi_db_display_interfaces` lists, installs, or removes global `_OSI` strings.
- Resource helpers `acpi_db_display_template`, `acpi_dm_compare_aml_resources`, `acpi_dm_test_resource_conversion`, `acpi_db_device_resources`, and `acpi_db_display_resources` exercise `_PRT`, `_CRS`, `_PRS`, `_AEI`, `_SRS`, resource walkers, and AML round-trip conversion.
- Hardware simulation helpers include `acpi_db_generate_interrupt`, `acpi_db_generate_gpe`, `acpi_db_generate_sci`, and `acpi_db_trace`.

## Control Flow
- Debugger command handlers are largely command-entry functions called from `dbinput.c`.
- `acpi_db_convert_to_node` is a shared pre-step for commands that accept either addresses or names.
- Resource inspection flow is layered:
  - find device/resource methods;
  - evaluate the raw method (`_PRT`, `_CRS`, `_PRS`, `_AEI`);
  - call higher-level ACPICA resource APIs to decode/dump results;
  - for `_CRS`, walk resources, dump them, round-trip back to AML, compare descriptor-by-descriptor, then try `_SRS`.
- Sleep simulation follows the real ACPICA sequence: query sleep types, `acpi_enter_sleep_state_prep`, `acpi_enter_sleep_state`, `acpi_leave_sleep_state_prep`, and `acpi_leave_sleep_state`.
- Trace control updates global trace settings and optional method-name filters, then delegates to `acpi_debug_trace`.

## Dependencies
- Includes `accommon.h`, `acevents.h`, `acdebug.h`, `acnamesp.h`, `acresrc.h`, and `actables.h`.
- Uses table-manager interfaces, event/GPE dispatch, namespace lookup, resource conversion/dump APIs, and many ACPICA globals.
- Hardware simulation paths depend on non-reduced-hardware builds.

## Integration Points
- `dbinput.c` dispatches user commands directly into these functions.
- Table-management integration is explicit through `actables.h` APIs.
- Resource integration is deep: this file is one of the main debugger consumers of `acresrc.h` and AML/resource round-trip logic.
- Event and trace integration connect debugger commands to live ACPICA event delivery and execution tracing.

## Risks
- Numeric pointer input in `acpi_db_convert_to_node` is powerful but hazardous; it trusts readability and descriptor-type checks to avoid bad access.
- `_CRS` round-trip comparison is useful for diagnostics but depends on exact descriptor-length/type helpers, so false mismatches or missed mismatches are possible if those helpers drift.
- Some commands mutate live subsystem state: unloading tables, installing/removing interfaces, sending notifies, running `_SRS`, or simulating interrupts.
- `acpi_db_trace` allocates and replaces a global method-name filter, so trace state lifetime must remain synchronized with debugger sessions.

## Test/Build Signals
- `#if (!ACPI_REDUCED_HARDWARE)` gates the GPE/SCI paths, showing these commands are build-profile dependent.
- Resource commands explicitly exercise `acpi_walk_resources`, `acpi_walk_resource_buffer`, `acpi_get_current_resources`, `acpi_set_current_resources`, and AML round-trip conversion, making this file a practical integration-test harness.
- Table listing validates tables before printing them, which is a runtime signal that debugger table inspection also serves as a table-integrity check.
