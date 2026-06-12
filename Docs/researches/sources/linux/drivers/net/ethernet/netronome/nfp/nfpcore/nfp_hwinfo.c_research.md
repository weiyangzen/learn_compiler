# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_hwinfo.c

## Purpose
This file reads and validates the firmware-provided hardware information table, then provides key/value lookup helpers for driver policy and board metadata.

## Important APIs/Data Structures
The private table view is `struct nfp_hwinfo`, with version, size, v2 limit/reserved fields, and packed key/value data. Public APIs are `nfp_hwinfo_read()`, `nfp_hwinfo_lookup()`, `nfp_hwinfo_get_packed_strings()`, and `nfp_hwinfo_get_packed_str_size()`.

## Control Flow
`nfp_hwinfo_read()` calls `hwinfo_fetch()`, which repeatedly tries to acquire the `NFP_RESOURCE_NFP_HWINFO` resource or falls back to a classic MU address. It reads the table, rejects updating or unknown-version data, validates CRC and packed string bounds, then returns the in-memory copy. Lookups linearly scan packed key/value strings.

## Dependencies
It depends on CPP reads, resource acquisition, POSIX CRC32, Linux timing/sleep helpers, and NFP resource-name constants from `nfp.h`.

## Integration Points
Other driver components can query HWInfo keys directly or through NSP lookup commands. The file provides the local table parser for keys used in firmware-loading, board policy, and device configuration paths.

## Risks
The code only accepts HWInfo v2 at runtime despite comments documenting v1. CRC, size, and string-walk validation protect against corrupt firmware data. Waiting during updates can time out and return NULL, so callers must handle missing HWInfo.

## Test/Build Signals
Runtime signals include CRC mismatch logs, unknown version logs, and `NFP access error` on fetch timeout. Successful operation is observable through valid key lookup results after `nfp_hwinfo_read()`.
