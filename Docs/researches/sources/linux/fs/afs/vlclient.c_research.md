# Research: sources/linux/fs/afs/vlclient.c

## Purpose
This file contains AFS/YFS Volume Location Service client stubs. It marshals VL RPC requests, unmarshals VLDB entries, file-server endpoint lists, capability replies, and YFS cell names, and records per-call status back into the VL cursor for rotation decisions.

## Important APIs/Data Structures
- `afs_vl_get_entry_by_name_u()` performs `VL.GetEntryByNameU` and returns `struct afs_vldb_entry`.
- `afs_vl_get_addrs_u()` performs `VL.GetAddrsU` for a server UUID and returns `struct afs_addr_list`.
- `afs_vl_get_capabilities()` sends an asynchronous `VL.GetCapabilities` probe and returns the call object.
- `afs_yfsvl_get_endpoints()` performs `YFSVL.GetEndpoints` and returns endpoint addresses.
- `afs_yfsvl_get_cell_name()` performs `YFSVL.GetCellName`.
- `struct afs_call_type` instances bind operation names, opcodes, delivery state machines, completion callbacks, and destructors.

## Control Flow
Each dispatch function allocates an `afs_call`, fills request XDR fields, assigns the cursor key, peer, service ID, and return storage, sends the call, waits if synchronous, copies `abort_code`, `error`, and `responded` back to the cursor, then drops the call. On error, allocated return objects are released and the error is returned as `ERR_PTR`.

Reply delivery functions are staged by `call->unmarshall`. `VL.GetEntryByNameU` transfers a fixed reply and converts name, server UUIDs, flags, address versions, volume IDs, and existence bits into `struct afs_vldb_entry`. `VL.GetAddrsU` first extracts UUID/uniquifier/counts, allocates an address list, and then streams IPv4 addresses in groups. `VL.GetCapabilities` reads a word count and discards capability words for now; completion is delegated to the probe result handler. `YFSVL.GetEndpoints` parses typed IPv4/IPv6 endpoint arrays for file-server endpoints and skips volume endpoints after validation. `YFSVL.GetCellName` reads a bounded padded string into a heap buffer.

## Dependencies
The file uses RXRPC/AFS call helpers (`afs_alloc_flat_call`, `afs_make_call`, `afs_wait_for_call_to_complete`, `afs_transfer_reply`, extraction helpers), XDR VL structures from AFS headers, YFS protocol constants, UUID conversion, address-list allocation/merge helpers, byte-order conversions, and tracepoints.

## Integration Points
`volume.c` uses `afs_vl_get_entry_by_name_u()` via the VL cursor to create/update volumes. Server discovery code uses `afs_vl_get_addrs_u()` and `afs_yfsvl_get_endpoints()` to resolve file-server addresses. `vl_probe.c` relies on `afs_vl_get_capabilities()` for asynchronous server probing, including its destructor releasing the held address-list and server references. `vl_rotate.c` reads cursor call results set by these RPC helpers.

## Risks
Protocol parsing must validate counts and lengths before allocation or merge; YFS endpoint parsing has several protocol-error exits for malformed types and lengths. `VL.GetCapabilities` currently discards capability contents, so feature detection is limited to service response identity. Request padding and UUID byte-order conversion are easy to break. Returned objects are owned by callers only on successful cursor completion; error paths must not leak partial address lists or strings.

## Test/Build Signals
Compilation requires matching VL/YFS protocol structure definitions and call helpers. Runtime tests should include VLDB lookups by name and decimal volume ID, truncated or overlarge server counts, UUID address lookups, YFS endpoint replies containing IPv4 and IPv6 entries, malformed endpoint lengths, capability probe cancellation, and cell-name length bounds.
