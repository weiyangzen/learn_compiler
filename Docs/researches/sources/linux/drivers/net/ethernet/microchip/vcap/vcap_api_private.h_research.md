# Research: sources/linux/drivers/net/ethernet/microchip/vcap/vcap_api_private.h

## Purpose
`vcap_api_private.h` defines the private implementation contract shared by the core VCAP API, debugfs code, and KUnit tests. It wraps the public client rule in internal state, defines rule storage states and bitstream iterator state, and declares non-client helpers for encoding/decoding, model lookup, cache erasure, and keyset discovery.

## Important APIs/Data Structures
- `to_intrule(rule)` converts a client-facing `struct vcap_rule *` to its containing `struct vcap_rule_internal *`.
- `enum vcap_rule_state` distinguishes permanent hardware rules, enabled rules that can be disabled, and disabled software-stored rules.
- `struct vcap_rule_internal` embeds `struct vcap_rule data` and adds admin/netdev/control pointers, list linkage, sort key, subword/register sizing, address, counter id, cached counter value, rule size, and rule state.
- `struct vcap_stream_iter` tracks bit offset, subword width, registers per subword, current register index/bit position, and the current typegroup.
- Declared helpers include `vcap_api_check`, `vcap_erase_cache`, iterator functions, key/action model lookup helpers, name helpers for actionsets/actions, raw address keyset detection, stream keyset discovery, rule keyset discovery, and rule decoding.

## Control Flow
This header does not execute logic, but it defines how public rule pointers move through the implementation. Client APIs receive `struct vcap_rule *`, immediately convert with `to_intrule`, and then use the added internal fields to locate the VCAP admin, encode based on model widths, choose hardware addresses, lock the admin, read/write counters, and manage enabled or disabled rule storage.

The iterator declarations support the low-level bitstream flow: initialize at a model field offset, skip typegroup ranges, advance bit-by-bit, and update the target cache register/bit position. Decode and debugfs paths use the same private helpers to reconstruct rules from cache streams.

## Dependencies
- Includes Linux `types.h`.
- Includes `vcap_api.h` for base VCAP structures, model types, cache data, and admin/control definitions.
- Includes `vcap_api_client.h` for client key/action field structures and counters.
- Implementations live primarily in `vcap_api.c`, with debug consumers in `vcap_api_debugfs.c`.

## Integration Points
- `vcap_api.c` owns most declarations here and uses them to keep internal state out of the public client header.
- `vcap_api_debugfs.c` includes this header to access `struct vcap_rule_internal`, rule states, and decode/keyset helpers.
- KUnit files rely on this private interface indirectly through inclusion from implementation files, allowing tests to inspect internals and static behavior.

## Risks
- `to_intrule` assumes the public rule pointer is the embedded `data` member of `struct vcap_rule_internal`; using it on any other allocation corrupts interpretation.
- Private state fields such as `size`, `addr`, `keyset_sw_regs`, and `actionset_sw_regs` must be initialized by validation before hardware operations.
- Exposing private declarations to debugfs creates tight coupling: changes to internal rule state can require debugfs and tests to move together.
- Iterator correctness is central to all encoding/decoding. A small offset/typegroup mistake affects every field encoded into hardware cache streams.

## Test/Build Signals
- Compile failures in `vcap_api.c` or `vcap_api_debugfs.c` are the primary signal for private interface drift.
- `vcap_api_kunit.c` covers iterator behavior, rule internal sizing/addressing, decode-related field allocation, and state-dependent enable/disable flows through functions declared here.
- `vcap_api_debugfs_kunit.c` covers private decoded-rule and keyset-discovery helpers through debugfs output tests.
