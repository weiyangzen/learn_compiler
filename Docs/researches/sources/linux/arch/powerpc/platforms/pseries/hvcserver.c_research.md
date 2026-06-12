# Research: sources/linux/arch/powerpc/platforms/pseries/hvcserver.c

## Purpose
This module implements the pSeries virtual terminal server API. It lets callers discover partner consoles attached to a vty-server adapter and establish or free virtual terminal server connections through hypervisor calls.

## Important APIs/data structures
The public APIs are `hvcs_get_partner_info()`, `hvcs_free_partner_info()`, `hvcs_register_connection()`, and `hvcs_free_connection()`. They operate on `struct hvcs_partner_info` lists, using a caller-supplied page buffer as firmware iteration state. `hvcs_convert()` is the local return-code translator from hcall status to Linux errno values.

## Control flow
Partner discovery zeroes the supplied page buffer, initializes an empty list, then repeatedly calls `H_VTERM_PARTNER_INFO` via `hvcs_next_partner()`. Each returned record is decoded from big-endian fields into a newly allocated `hvcs_partner_info` object and appended to the caller's list until the hypervisor returns the all-ones sentinel. Connection management is simpler: register invokes `H_REGISTER_VTERM` and free invokes `H_FREE_VTERM`, both returning translated errnos.

## Dependencies
The module depends on pSeries hypervisor call wrappers, the `asm/hvcserver.h` ABI, list management, and physical-address translation for the shared page buffer.

## Integration points
It underpins higher-level HVCS console server code and any kernel components that need to enumerate or manage vty-server partner relationships on pSeries.

## Risks
The API requires callers to provide and manage a page-sized buffer correctly, including contexts where GFP allocation is undesirable. Hypervisor return semantics are odd enough that callers may need to refresh partner info and retry after `-EINVAL`. The module also allocates small list nodes with `GFP_ATOMIC`, so memory pressure can cause transient failures.

## Test/build signals
This object is built when `CONFIG_HVCS` is enabled. Runtime validation includes successful partner enumeration, correct cleanup through `hvcs_free_partner_info()`, and stable connection registration/freeing behavior under busy or invalid-partner conditions.
