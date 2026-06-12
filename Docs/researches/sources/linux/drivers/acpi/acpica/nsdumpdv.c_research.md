# Research: sources/linux/drivers/acpi/acpica/nsdumpdv.c

**Purpose**
This file contains an obsolete, debug-only helper for dumping root-bus device objects and selected identification fields.

**Important APIs/Data Structures**
- `acpi_ns_dump_root_devices()`: entry point that walks `\_SB` for `ACPI_TYPE_DEVICE`.
- `acpi_ns_dump_one_device(...)`: callback that delegates to `acpi_ns_dump_one_object` and then queries `acpi_get_object_info`.
- Uses `struct acpi_buffer` and `struct acpi_device_info`.

**Control Flow**
The module is compiled only under `ACPI_OBSOLETE_FUNCTIONS` plus debug/debugger support. The entry point first checks table-trace debug enablement, resolves the `\_SB` handle, prints a heading, and walks the namespace for device nodes. Each callback emits the generic object dump and then prints HID and ADR information when `acpi_get_object_info` succeeds.

**Dependencies**
Depends on namespace walking, `acpi_ns_dump_one_object` from `nsdump.c`, `acpi_get_handle`, and object-info construction from elsewhere in ACPICA.

**Integration Points**
This file is purely diagnostic. Its only real integration path is through debug builds that want a compact inventory of namespace devices under the system bus.

**Risks**
Given the file’s obsolete/debug-only status, the main risk is interface drift with `acpi_device_info` or object-info retrieval rather than production behavior changes.

**Test/Build Signals**
Compile-time guards are the strongest signal here. Any validation should focus on successful `\_SB` resolution, namespace walking, and graceful behavior when object-info fetches fail.
