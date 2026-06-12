# Research: sources/linux/drivers/acpi/nhlt.c

## Purpose
`nhlt.c` provides shared helper routines for reading the ACPI Non-HD Audio Link Table (NHLT). It gives audio drivers a compact way to obtain the global NHLT table, search endpoints and format configurations, and derive microphone-array counts from endpoint capabilities.

## Important APIs/Data Structures
The central state is the process-global `acpi_gbl_nhlt`, with `empty_nhlt` used as a no-table fallback.

Important exported APIs are:
- `acpi_nhlt_get_gbl_table()`
- `acpi_nhlt_put_gbl_table()`
- `acpi_nhlt_endpoint_match()`
- `acpi_nhlt_tb_find_endpoint()` / `acpi_nhlt_find_endpoint()`
- `acpi_nhlt_endpoint_find_fmtcfg()`
- `acpi_nhlt_tb_find_fmtcfg()` / `acpi_nhlt_find_fmtcfg()`
- `acpi_nhlt_endpoint_mic_count()`

The code depends heavily on the ACPI NHLT structure definitions and iterator macros from `<acpi/nhlt.h>`.

## Control Flow
Initialization is explicit: callers first invoke `acpi_nhlt_get_gbl_table()`, which looks up table index 0 and falls back to `empty_nhlt` if no NHLT is present.

Search helpers are straightforward iterator-based scans. `acpi_nhlt_endpoint_match()` applies optional filters, and the `*_find_endpoint()` / `*_find_fmtcfg()` helpers walk table endpoints or per-endpoint format-config spaces until they find a match.

`acpi_nhlt_endpoint_mic_count()` contains the most logic. It first requires a PDM endpoint, then computes a maximum channel count from format descriptors. After that it inspects endpoint capabilities: if the endpoint is not a microphone-array config, it falls back to the maximum channel count; if it is a known array type, it returns a canonical mic count; if it is a vendor array, it validates the vendor payload shape before returning `mics_count`.

## Dependencies
The file depends on ACPI core table APIs, the NHLT type/iterator definitions, generic kernel utility headers, and audio-firmware consumers elsewhere in the tree.

## Integration Points
This file is a helper library rather than a device driver. Audio drivers can use it to avoid parsing raw NHLT byte layouts themselves.

Its global-table ownership model means callers are expected to pair `acpi_nhlt_get_gbl_table()` and `acpi_nhlt_put_gbl_table()` around NHLT usage.

## Risks
`acpi_nhlt_find_endpoint()` and `acpi_nhlt_find_fmtcfg()` explicitly only search NHLT table index 0, so multi-table systems would not be fully covered.

Mic-array parsing trusts firmware capability blobs after minimal shape checks. Malformed vendor configs return `-EINVAL`, but some nonsensical standard configs degrade to channel-count fallback.

Using `empty_nhlt` avoids null dereferences, but it also means consumers must distinguish “no table” from “empty table” based on the return status if that difference matters.

## Test/Build Signals
The file exports GPL symbols, so successful linkage by audio drivers is a concrete build signal.

There are no tests here. Practical runtime signals are correct endpoint lookup, format matching, and microphone-count derivation on systems that expose NHLT firmware data.
