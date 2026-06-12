# Research: sources/linux/drivers/acpi/acpica/nsxfname.c

## Purpose
`nsxfname.c` implements public namespace/name-oriented APIs. It resolves handles from pathnames, returns namespace names for handles, gathers descriptive information about devices/processors by querying standard control methods, and installs a single AML method from a supplied table buffer.

## Important APIs/Data Structures
- `acpi_get_handle()` resolves an absolute or parent-relative pathname into an `acpi_handle`.
- `acpi_get_name()` returns either the full pathname or a single ACPI name segment for a handle.
- `acpi_get_object_info()` builds a variable-sized `struct acpi_device_info` plus appended ID strings for devices, processors, and methods.
- `acpi_install_method()` parses raw table AML for one `Method` opcode and installs or replaces the corresponding namespace method object.
- `acpi_ns_copy_device_id()` is the local packing helper that copies `struct acpi_pnp_device_id` strings into the tail of the allocated `acpi_device_info` buffer.

## Control Flow
- Handle lookup validates the combination of parent handle and pathname, special-cases the root pathname, and then delegates to `acpi_ns_get_node()`.
- Name lookup validates the output buffer, acquires the namespace mutex, and dispatches to either `acpi_ns_handle_to_pathname()` or `acpi_ns_handle_to_name()`.
- Object-info generation snapshots fixed node data while holding the namespace mutex, releases the mutex, then executes standard methods such as `_HID`, `_UID`, `_CID`, `_CLS`, `_ADR`, `_sx_w`, and `_sx_d` to size and populate a single return buffer.
- Method installation validates that the supplied table is DSDT/SSDT, peeks the first AML opcode, parses the method namestring and package boundaries with parser helpers, allocates an internal method object, looks up or creates the target namespace node, and attaches the new method descriptor.

## Dependencies
- Includes `acparser.h` and `amlcode.h` because `acpi_install_method()` parses raw AML rather than going through a full table load path.
- Depends on namespace helpers from `acnamesp.h`, evaluation helpers like `acpi_ut_execute_HID()`/`UID()`/`CID()`/`CLS()`, and mutex services from `accommon.h`.
- Uses parser utilities from `psparse.c`/`psargs.c` such as `acpi_ps_peek_opcode()`, `acpi_ps_get_opcode_size()`, `acpi_ps_get_next_package_end()`, and `acpi_ps_get_next_namestring()`.

## Integration Points
- `acpi_get_handle()` and `acpi_get_name()` are canonical public namespace conversion APIs used by drivers and ACPICA front-ends.
- `acpi_get_object_info()` is part of device discovery and enumeration flows, packaging firmware IDs and power-state capability hints for consumers.
- `acpi_install_method()` supports dynamic method replacement or injection without reloading an entire table.

## Risks
- `acpi_get_object_info()` intentionally executes only a constrained set of “safe” methods; adding more would risk side effects during namespace discovery.
- The returned device-info buffer packs variable-length string data immediately after fixed structs, so sizing mistakes would corrupt the layout.
- `acpi_install_method()` assumes the input table contains exactly one top-level control method and trusts low-level AML parsing helpers to identify its bounds correctly.
- Overwriting an existing namespace method is compatibility-friendly but makes ownership and hot-replacement bugs possible if callers use it carelessly.

## Test/Build Signals
- `EXPORT_ACPI_INTERFACES` and `ACPI_EXPORT_SYMBOL(...)` mark all major routines as public ACPICA entry points.
- The file’s comments explicitly document removed `_SUB` and `_STA` probing, which is a maintenance signal that method execution here is tightly controlled.
- Runtime validation signals include mutex failures, table-signature checks, and method-opcode checks rather than embedded tests.
