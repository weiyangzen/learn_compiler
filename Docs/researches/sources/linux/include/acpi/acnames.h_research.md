# Research: sources/linux/include/acpi/acnames.h

## Purpose
`acnames.h` defines common ACPI method names, root-path names, and namespace marker constants used across ACPICA and Linux ACPI code. It avoids duplicated string literals for well-known AML names such as `_HID`, `_CRS`, `_STA`, and sleep/wake methods.

## Important APIs/data structures
The file is macro-only. Important method-name macros include `METHOD_NAME__ADR`, `METHOD_NAME__CID`, `METHOD_NAME__CRS`, `METHOD_NAME__DSD`, `METHOD_NAME__HID`, `METHOD_NAME__PLD`, `METHOD_NAME__PRT`, `METHOD_NAME__STA`, and `METHOD_NAME__UID`. Root-qualified method path macros include `METHOD_PATHNAME__PTS`, `METHOD_PATHNAME__SST`, and `METHOD_PATHNAME__WAK`. Namespace constants include `ACPI_ROOT_NAME`, `ACPI_ROOT_PATHNAME`, `ACPI_NAMESPACE_ROOT`, and `ACPI_NS_ROOT_PATH`.

## Control flow
There is no local control flow. Consumers pass these strings or integer name constants into namespace lookup, method evaluation, and object-walking routines; those operations then drive actual AML evaluation.

## Dependencies
The integer constants depend on fixed-width type `u32` and on ACPI's four-character name segment layout. The file is included early by `acpi.h` so later type, exception, table, and interface headers can refer to canonical names.

## Integration points
Integration points include namespace lookup through `acpi_get_handle()`, method execution through `acpi_evaluate_object()`, Linux helper wrappers in `acpi_bus.h`, and code that identifies root namespace nodes or common device methods.

## Risks
ACPI names are fixed four-byte identifiers with special spelling, including underscores. A typo or incorrect root prefix changes firmware lookup behavior. The integer encodings are byte-order-sensitive ACPICA constants; they should not be casually recomputed in generic code.

## Test/build signals
Compile coverage from `acpi.h` users catches missing definitions. Runtime signals include successful evaluation of common methods such as `_HID`, `_CID`, `_STA`, `_CRS`, `_DSD`, `_PLD`, `_PTS`, and `_WAK` on systems with ACPI firmware.
