# Research: sources/linux/drivers/net/ethernet/microchip/vcap/vcap_api_kunit.c

## Purpose
`vcap_api_kunit.c` is the main KUnit test companion for the VCAP API implementation. It provides a synthetic platform backend and validates bitstream encoding, model lookup helpers, field add/modify behavior, rule validation, rule insertion/deletion address management, counters, key filtering, and chained lookup state.

## Important APIs/Data Structures
- Test fixtures include `test_vctrl`, `test_callbacks`, `test_netdev`, `test_hw_cache`, update-address tracking, init tracking, move tracking, and cache erase state.
- Fake callbacks implement every required `struct vcap_operations` slot used by `vcap_api_check`.
- `vcap_test_api_init` initializes the shared control/admin lists, mutex, rule list, enabled-port list, and per-test tracking state.
- `test_vcap_xn_rule_creator` builds validated rules with selected chain, user, priority, id, expected size, and expected address.
- Registered suites cover rule enablement, removal, insertion, counters, support helpers, full-rule behavior, rule values, and encoding.

## Control Flow
The first part of the file defines a fake platform. Cache write inverts mask stream words to emulate the hardware representation used by the implementation; cache read inverts them back before decode. Update, init, and move callbacks record parameters so tests can assert hardware-address behavior without real hardware.

Encoding tests call static helpers exposed by inclusion from `vcap_api.c`: iterator setup/advance, typegroup encoding, bit and field encoding, key/action field encoding, and keyset/actionset metadata lookup. These tests validate exact stream words and iterator positions.

Rule value tests allocate local rules and verify that add helpers create the correct list nodes, field ids, types, values, and masks for bit, u32, u128, and selected actions.

Full-rule tests allocate a real rule, add keys/actions, validate it, enable lookup chains, add it, inspect resulting address/update sequences, and delete it.

Insertion/removal tests create multiple rules of different sizes and priorities, then assert sorted addresses, move offsets/counts, init ranges, and `last_used_addr` changes. Counter tests validate dedicated counter ids and sticky/count read/write paths. Support tests cover `vcap_is_next_lookup`, `vcap_filter_rule_keys`, and internal chain-path helpers.

## Dependencies
- Includes KUnit, `vcap_api.h`, `vcap_api_client.h`, and `vcap_model_kunit.h`.
- It is included by `vcap_api.c` under `CONFIG_VCAP_KUNIT_TEST`, giving it direct access to static functions and private implementation details.
- Depends on generated KUnit model fixtures for VCAP types, keysets, actionsets, fields, typegroups, and statistics names.

## Integration Points
- The fake `struct vcap_operations` documents the callback contract expected from real platform drivers.
- The test suites exercise both public APIs and static helpers, making them a regression net for clients, debugfs, and hardware callback sequencing.
- Rule insertion/deletion tests are particularly tied to the admin address model used by real VCAP instances.

## Risks
- The tests are tightly coupled to exact generated model data and exact encoded words; model fixture changes can require broad expected-value updates.
- Inclusion through `vcap_api.c` gives excellent static-helper coverage but means this file is not independent of implementation layout.
- The fake callbacks emulate cache semantics but do not model hardware latency, partial failures, concurrent callers, or all possible VCAP types.
- Some internal helper tests rely on static functions that are not part of the exported client ABI, so refactors may break tests without changing external behavior.

## Test/Build Signals
- Registers eight KUnit suites: rule enable, rule remove, rule insert, rule counter, support, full rule, rule value, and encoding.
- Passing tests indicate that core encoding, validation, rule storage, move/init sequencing, and counters match the current KUnit model.
- Build is gated by `CONFIG_VCAP_KUNIT_TEST` via the include in `vcap_api.c`.
