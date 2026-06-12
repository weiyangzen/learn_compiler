# Research: sources/linux/include/linux/prmt.h

## Purpose
Declares the ACPI Platform Runtime Mechanism Table interface for initializing PRM support and invoking firmware PRM handlers.

## Important APIs/Data Structures
The APIs are `init_prmt()`, `acpi_prm_handler_available()`, and `acpi_call_prm_handler()`. Handler identity is represented by `guid_t` from `linux/uuid.h`.

## Control Flow
When `CONFIG_ACPI_PRMT` is enabled, the functions are provided by the ACPI PRMT implementation. Otherwise, initialization is a no-op, availability is false, and calls return `-EOPNOTSUPP`.

## Dependencies
Depends on `linux/uuid.h` and the ACPI PRMT Kconfig symbol.

## Integration Points
ACPI or platform drivers can query whether a GUID-backed PRM handler exists and invoke it with an opaque parameter buffer.

## Risks
The header exposes a firmware-call boundary. Callers must validate GUIDs and parameter buffer layout externally; the disabled stubs make feature probing mandatory.

## Test/Build Signals
Builds with and without `CONFIG_ACPI_PRMT` should compile. Runtime validation should cover missing handler GUIDs, successful handler calls, and unsupported-kernel paths.
