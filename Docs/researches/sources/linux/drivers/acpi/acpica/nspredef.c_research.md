# Research: sources/linux/drivers/acpi/acpica/nspredef.c

**Purpose**
This file validates return values from predefined ACPI names against ACPICA’s predefined metadata and initiates simple or complex repairs when firmware returns the wrong shape.

**Important APIs/Data Structures**
- `acpi_ns_check_return_value(...)`.
- `acpi_ns_check_object_type(...)`.
- Internal helpers `acpi_ns_check_reference(...)` and `acpi_ns_get_bitmapped_type(...)`.
- Uses `struct acpi_evaluate_info`, namespace node flags, and predefined return-type bitmaps such as `ACPI_RTYPE_INTEGER`/`PACKAGE`/`REFERENCE`.

**Control Flow**
Return checking is skipped for non-predefined names and for failed evaluations that produced no usable return status. It also exits early when auto-repair is disabled, when no return is expected, or when any return type is acceptable. Otherwise it validates the main object type, allows reference-type specialization checks, invokes `acpi_ns_simple_repair` for mismatches, and, for packages, delegates deeper structural validation to `acpi_ns_check_package`. After that it runs `acpi_ns_complex_repairs` for name-specific post-processing. If validation fails or repairs occur, the node is marked `ANOBJ_EVALUATED` to suppress duplicate warnings.

**Dependencies**
Depends on predefined-name metadata, package validation (`nsprepkg.c`), simple/complex repair logic, and ACPICA warning/reporting macros.

**Integration Points**
`nseval.c` calls this after every predefined-name evaluation, making it the main quality gate between firmware return objects and ACPICA consumers.

**Risks**
This layer intentionally mutates or suppresses bad firmware outputs, so over-aggressive repair could hide real incompatibilities, while under-repair leaves broken BIOS behavior exposed to drivers.

**Test/Build Signals**
Coverage should include missing returns, unexpected namespace-node returns, reference-class mismatches, package validation handoff, and node flagging after a repaired or invalid result.
