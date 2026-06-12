# Research: sources/linux/include/acpi/nhlt.h

## Purpose
Provides Linux helper macros and APIs for parsing the ACPI Non-HDA Link Table used by audio drivers to discover endpoints, formats, and microphone topology.

## Important APIs/Data Structures
Important APIs include `acpi_nhlt_get_gbl_table()`, `acpi_nhlt_put_gbl_table()`, endpoint and format lookup helpers, `acpi_nhlt_endpoint_match()`, and `acpi_nhlt_endpoint_mic_count()`. Iterator macros `for_each_nhlt_endpoint`, `for_each_nhlt_fmtcfg`, and `for_each_nhlt_endpoint_fmtcfg` walk variable-length table data.

## Control Flow
The header computes endpoint configuration and format-configuration addresses by pointer arithmetic over packed ACPI structures. Kconfig selects real helpers when `CONFIG_ACPI_NHLT` is enabled and null/error stubs otherwise.

## Dependencies
Includes Linux ACPI, kconfig, overflow, and type headers. NHLT table structures and constants are defined in `actbl2.h`.

## Integration Points
Used by Intel and other ACPI audio drivers to locate matching endpoints by link type, device type, direction, bus ID, audio format, and microphone count.

## Risks
The iterators rely on firmware length/count fields, so malformed NHLT tables can cause bad pointer arithmetic unless implementation code validates bounds. Global table lifetime requires paired get/put calls.

## Test/Build Signals
Build with and without `CONFIG_ACPI_NHLT` verifies APIs and stubs. Runtime signal is successful sound-driver endpoint matching and format negotiation from NHLT data.
