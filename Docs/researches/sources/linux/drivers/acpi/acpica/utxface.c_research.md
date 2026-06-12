# Research: sources/linux/drivers/acpi/acpica/utxface.c

## Purpose
This file implements miscellaneous exported ACPICA external interfaces that do not belong in more specialized modules. It provides shutdown, cache purging, `_OSI` management wrappers, operation-region overlap checking, and `_PLD` buffer decoding for external consumers.

## Important APIs/Data Structures
Important exported APIs here are `acpi_terminate()`, `acpi_purge_cached_objects()`, `acpi_install_interface()`, `acpi_remove_interface()`, `acpi_install_interface_handler()`, `acpi_update_interfaces()`, `acpi_check_address_range()`, and `acpi_decode_pld_buffer()`. Under `ACPI_FUTURE_USAGE`, the file also contains `acpi_subsystem_status()`, `acpi_get_system_info()`, `acpi_get_statistics()`, and `acpi_install_initialization_handler()`. `acpi_decode_pld_buffer()` fills `struct acpi_pld_info` from a packed `_PLD` buffer.

## Control Flow
The wrapper functions mostly validate parameters, acquire the `_OSI` or namespace mutex when required, delegate to lower-level helpers, and export the results. `acpi_terminate()` performs ordered subsystem shutdown by stopping core services before deleting mutexes and finally terminating the OS layer. `acpi_decode_pld_buffer()` is a structured unpacker: it validates minimum size, allocates a zeroed `acpi_pld_info`, extracts bitfields from successive dwords using `ACPI_PLD_GET_*` macros, conditionally decodes revision-2 offsets, and returns the populated structure.

## Dependencies
This file depends on lower-level ACPICA modules such as `utmutex`, `utosi`, namespace range-checking, cache objects, and PLD bitfield macros. Exported interfaces are decorated with `ACPI_EXPORT_SYMBOL*` because they are part of the ACPICA external surface.

## Integration Points
Kernel or host-side drivers use this file's exported functions rather than calling `utosi` or namespace internals directly. The `_PLD` decode helper is especially relevant for device drivers that consume `_PLD` firmware data and want a typed structure instead of raw bit-packed bytes.

## Risks
These are externally visible APIs, so parameter validation and lock coverage matter more than in internal-only helpers. The `ACPI_FUTURE_USAGE` block shows that some interfaces may be omitted in certain builds, so consumers must not assume every symbol is always present.

## Test/Build Signals
Useful signals include successful orderly termination, correct duplicate-handler rejection for `_OSI` interface handlers, proper interface add/remove/update behavior through the wrapper layer, accurate conflict counts from address-range checks, and correct `_PLD` decoding for revision-1 and revision-2 buffers.
