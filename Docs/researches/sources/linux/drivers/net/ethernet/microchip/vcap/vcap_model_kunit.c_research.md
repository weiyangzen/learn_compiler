# Research: sources/linux/drivers/net/ethernet/microchip/vcap/vcap_model_kunit.c

## Purpose
This file provides a static VCAP model used by KUnit tests for the Microchip VCAP API. It is data-heavy rather than control-heavy: it describes test instances of IS0, IS2, and ES2 VCAP blocks, their keyfield/actionfield layouts, typegroup encodings, field-set maps, and human-readable field names.

## Important APIs/data structures
The public data exported by the file is `kunit_test_vcaps[]` and `kunit_test_vcap_stats`. `kunit_test_vcaps[]` is indexed by `VCAP_TYPE_IS0`, `VCAP_TYPE_IS2`, and `VCAP_TYPE_ES2` and fills `struct vcap_info` with row counts, subword counts, widths, default counter counts, key/action set tables, map sizes, and typegroup table pointers. `kunit_test_vcap_stats` provides model-wide names and count metadata for debug and validation.

Most of the file consists of `static const struct vcap_field` arrays such as `is0_ll_full_keyfield`, `is2_ip4_tcp_udp_keyfield`, and `es2_ip6_vid_keyfield`. These define field offsets and widths for each keyset/actionset. `static const struct vcap_set` arrays describe set IDs, sw-per-item layout, and type IDs. Pointer maps such as `is0_keyfield_set_map[]` and `es2_actionfield_set_map[]` connect enum set IDs to the relevant field arrays. `struct vcap_typegroup` arrays describe typegroup bit positions and values for packed VCAP entries.

## Control flow
There is no executable control flow beyond static initialization. Test code includes the declared symbols, indexes the `struct vcap_info` array by VCAP type, then walks the table pointers and sizes to exercise VCAP API packing, validation, lookup, and name resolution behavior.

## Dependencies
The file includes Linux type/kernel headers and the local `vcap_api.h` plus `vcap_model_kunit.h`. It depends on enum values and structures from the VCAP API contract, including VCAP type IDs, keyfield IDs, actionfield IDs, keyfield-set IDs, actionfield-set IDs, and `VCAP_BIT`/typegroup semantics. The table contents assume the consumer honors `ARRAY_SIZE()` values and map sizes rather than probing past the declared arrays.

## Integration points
The direct integration point is KUnit-facing model data, not hardware access. `vcap_api_kunit.c` and related tests can use this model as a predictable fixture for IS0/IS2/ES2 behavior. The `.name` fields in `kunit_test_vcaps[]` and the name arrays in `kunit_test_vcap_stats` are also integration points for debug or error reporting paths that stringify VCAP metadata.

## Risks
Because this is a generated-style model, the main risk is metadata drift: enum ordering, field offsets, field widths, set IDs, map ordering, or typegroup values can silently invalidate tests if they stop matching the VCAP API definitions. The pointer maps must stay aligned with their companion size variables. Another risk is that tests may treat this fixture as representative of all hardware VCAP variants even though it only models three test blocks.

## Test/build signals
This file has no module entry points and no runtime probes. Build health is signaled by successful compilation against the VCAP API structures and enums. Test health is signaled by KUnit consumers being able to load `kunit_test_vcaps[]` and `kunit_test_vcap_stats`, enumerate the three modeled VCAPs, and validate packing/name behavior without table-bound, offset, or typegroup mismatches.
