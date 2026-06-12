# Research: sources/linux/include/acpi/acpi.h

## Purpose
`acpi.h` is the master public ACPICA include. It provides a single ordered entry point for code that needs ACPICA environment definitions, common names, types, exceptions, table layouts, resource descriptors, OS services, and public subsystem interfaces.

## Important APIs/data structures
This header defines no new API of its own. Its important role is the include order: `platform/acenv.h`, `acnames.h`, `actypes.h`, `acexcep.h`, `actbl.h`, `acrestyp.h`, `platform/acenvex.h`, `acoutput.h`, `acpiosxf.h`, and `acpixf.h`.

## Control flow
There is no runtime control flow. The compile-time flow is the interface contract: consumers include this file and receive all public ACPICA types, macros, and prototypes in dependency-safe order.

## Dependencies
The file depends entirely on the included ACPICA headers and platform environment headers. The order is explicitly marked important because later headers require types and constants defined earlier.

## Integration points
ACPICA consumers use `#include <acpi/acpi.h>` as the public API boundary. Linux ACPI code can include narrower headers for subsystem details, but this file is the broad integration point for table parsing, AML evaluation, resource handling, output, OS services, and external interfaces.

## Risks
Reordering or removing includes can create subtle compile failures or change macro availability. Because this is a broad umbrella, including it from low-level headers can also increase dependency coupling and compile time.

## Test/build signals
The main signal is successful compilation of ACPICA and Linux ACPI consumers that include only `acpi.h` for public interfaces. A useful sanity check is a minimal translation unit that includes `acpi/acpi.h` and references representative types such as `acpi_status`, `struct acpi_table_header`, `struct acpi_resource`, and `acpi_initialize_subsystem`.
