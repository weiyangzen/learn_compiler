# Research: sources/linux/drivers/acpi/acpica/acglobal.h

## Purpose
`acglobal.h` is the declaration point for ACPICA global state. It exposes the subsystem-wide tables, caches, locks, counters, handlers, namespace roots, parser/disassembler toggles, debugger buffers, and application-only globals that let separate ACPICA modules coordinate runtime behavior.

## Important APIs/Data Structures
- Table globals: `acpi_gbl_root_table_list`, `acpi_gbl_DSDT`, `acpi_gbl_FACS`, FADT-derived GAS registers, and table indices.
- Locking globals: `acpi_gbl_mutex_info`, `acpi_gbl_global_lock_mutex`, `acpi_gbl_gpe_lock`, `acpi_gbl_namespace_rw_lock`.
- Cache and lifecycle globals: namespace/state/parse-node caches, owner-ID masks, startup flags, namespace-init flags.
- Event globals: GPE interrupt/block lists, fixed-event handlers, SCI handler list, global event handler.
- Debugger/disassembler/application globals: debugger command buffers, external-method tracking, comment/file trees, print buffers.

## Control Flow
This header does not execute logic, but it encodes ACPICA state transitions. Early init populates table globals and locks, namespace load consumes owner-ID and root-node globals, interpreter/runtime code updates counters and current walk state, event code uses GPE and fixed-event globals, and optional debugger/disassembler flows consume their own guarded state.

## Dependencies
It depends on almost every central ACPICA type: table descriptors, namespace nodes, caches, GPE structures, fixed-event metadata, parser objects, comment nodes, and debugger-only structures. Conditional blocks tie declarations to `ACPI_DEBUGGER`, `ACPI_DISASSEMBLER`, `ACPI_ASL_COMPILER`, and `ACPI_APPLICATION`.

## Integration Points
Every major ACPICA subsystem includes or indirectly depends on this header. It is the shared state spine between table management, namespace, parser, interpreter, hardware, events, debugger, and userland utilities.

## Risks
This file concentrates hidden coupling. Global variables increase the risk of initialization-order bugs, config-specific dead fields, and synchronization mistakes. Because debug, disassembler, and application globals live beside kernel/runtime globals, feature gating must stay precise.

## Test/Build Signals
The use of `ACPI_GLOBAL` and `ACPI_INIT_GLOBAL` is the main build signal; link correctness depends on exactly one definition and consistent declarations. Runtime validation is indirect and broad, because any subsystem can fail if one of these globals is wrong or mis-sequenced.
