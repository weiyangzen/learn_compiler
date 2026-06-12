# Research: sources/linux/drivers/acpi/acpica/aclocal.h

## Purpose
`aclocal.h` is the central internal-type header for ACPICA. It defines the namespace node layout, parse-object layout, interpreter state stacks, GPE/event structures, package/predefined-name metadata, register-bit metadata, and many shared enums, flags, and helper structs that other ACPICA modules build on.

## Important APIs/Data Structures
- Namespace core: `struct acpi_namespace_node`, `struct acpi_table_list`, `struct acpi_namestring_info`, `struct acpi_create_field_info`.
- Event core: `struct acpi_gpe_event_info`, `struct acpi_gpe_block_info`, `struct acpi_gpe_xrupt_info`, `struct acpi_fixed_event_info`, `struct acpi_ged_handler_info`.
- State machines: `union acpi_generic_state`, `struct acpi_control_state`, `struct acpi_thread_state`, `struct acpi_pscope_state`, `struct acpi_result_values`.
- Parser core: `struct acpi_opcode_info`, `union acpi_parse_object`, `struct acpi_parse_state`, parse flags, disassembly flags, comment/file nodes.
- Validation metadata: predefined-name/package structures and bitmapped internal/runtime type definitions.

## Control Flow
Although it contains no executable functions, this header encodes the runtime control flow of ACPICA. Namespace loading uses the node and namestring structures, parsing uses parse state and parse objects, method execution uses walk/thread/control/result states, and event dispatch uses the GPE and fixed-event structures defined here.

## Dependencies
It depends on ACPICA base types and is then consumed by nearly every internal subsystem. Several structure layouts are configuration-dependent, especially compiler/disassembler-only parse-object members and large-namespace-node extras.

## Integration Points
This file is a shared contract between parser, namespace, dispatcher, interpreter, hardware, events, debugger, and disassembler code. It is one of the most important internal integration points in ACPICA.

## Risks
The largest risk is layout sensitivity. Descriptor fields must stay aligned with other unions, packed sections support table/parsing assumptions, and many flags have dual meanings under different build modes. Small structural changes can ripple through caches, walkers, object casting, and debug tooling.

## Test/Build Signals
Successful compilation across all ACPICA subsystems is the first signal, because almost every object file includes or relies on these definitions. Runtime failures tied to this header usually appear as broad corruption: bad casts, broken namespace walks, invalid parse trees, or event-dispatch instability.
