# Research: sources/linux/include/net/cipso_ipv4.h

## Purpose
`cipso_ipv4.h` defines IPv4 CIPSO label constants, DOI mapping structures, cache interfaces, socket/request/skbuff labeling APIs, and validation helpers for NetLabel-enabled labeled networking.

## Important APIs/data structures
Key definitions include CIPSO tag constants, DOI mapping types, level/category limits, `struct cipso_v4_doi`, and `struct cipso_v4_std_map_tbl`. Public APIs cover DOI add/remove/get/walk/free, cache invalidation/add, error reporting, option validation, option lookup, and label set/delete/get operations for sockets, request sockets, and sk_buffs.

## Control flow
With `CONFIG_NETLABEL`, callers register DOI definitions, map local security attributes to CIPSO options, attach options to sockets or sk_buffs, and validate/parse options on receive. Without NetLabel, most APIs become no-op or `-ENOSYS` stubs, while the inline `cipso_v4_validate` still checks option length, DOI, and tag lengths.

## Dependencies
Dependencies include NetLabel security attributes and auditing, RCU/list/refcount primitives, sk_buffs, sockets, request sockets, atomics, and unaligned big-endian access.

## Integration points
The header integrates IPv4 option processing with LSM/NetLabel policy, per-socket and per-request security state, packet-level CIPSO options, and sysctl-controlled CIPSO cache behavior.

## Risks
CIPSO parsing is length-sensitive and option offsets are returned via pointer mutation. DOI mappings use invalid sentinel bits, so callers must preserve those semantics. Stub behavior under `!CONFIG_NETLABEL` can silently disable labeling paths if callers do not check errors.

## Test/build signals
Relevant build signals are `CONFIG_NETLABEL` and IPv4 option consumers. Tests should exercise DOI lifecycle, cache invalidation, socket/request/skbuff label round trips, invalid DOI zero handling, short option rejection, and malformed tag lengths.
