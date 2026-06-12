# Research: sources/linux/include/acpi/acuuid.h

## Purpose
Lists ACPI UUID/GUID string constants for standard device, controller, interface, TPM, NVDIMM, processor-property, and miscellaneous ACPI-specific identifiers.

## Important APIs/Data Structures
The file is macro-only. Notable definitions include `UUID_GPIO_CONTROLLER`, `UUID_POWER_BUTTON`, `UUID_CONTROL_METHOD_BATTERY`, `UUID_NFIT_DIMM`, persistent/volatile memory UUIDs, TPM function UUIDs, processor property UUIDs, and device graph/property UUIDs.

## Control Flow
There is no runtime control flow. Callers compare firmware-provided UUID strings or GUID values against these constants after converting to the format expected by their parser.

## Dependencies
The header is intentionally standalone and includes no other headers. It relies only on C preprocessor string macros.

## Integration Points
Used by ACPI device-property handling, NVDIMM/NFIT code, TPM ACPI support, battery extensions, processor property parsing, and graph/property discovery code.

## Risks
Typos or case-sensitive mismatches in UUID strings make firmware features undiscoverable. The file deliberately avoids dependencies, so consumers must handle GUID parsing and endianness elsewhere.

## Test/Build Signals
Build signal is simple inclusion without prerequisite headers. Runtime signal is successful matching of `_DSM`/device-property UUIDs for affected ACPI devices.
