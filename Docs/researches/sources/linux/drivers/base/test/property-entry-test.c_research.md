# Research: sources/linux/drivers/base/test/property-entry-test.c

## Purpose

This file is a KUnit test suite for the property-entry API and its software-node backed `fwnode` implementation. It verifies typed property reads, array counting semantics, string handling, boolean properties, inline-vs-out-of-line property duplication, and software-node reference properties.

## Important APIs/Data Structures

- The suite is built around `struct property_entry` initializers such as `PROPERTY_ENTRY_U8`, `PROPERTY_ENTRY_U32_ARRAY`, `PROPERTY_ENTRY_STRING_ARRAY`, `PROPERTY_ENTRY_BOOL`, and `PROPERTY_ENTRY_REF`.
- Core test helpers are the `fwnode_property_*` API, `property_entries_dup()`, `property_entries_free()`, `software_node_register_node_group()`, and `fwnode_create_software_node()`.
- Test cases:
  - `pe_test_uints`
  - `pe_test_uint_arrays`
  - `pe_test_strings`
  - `pe_test_bool`
  - `pe_test_move_inline_u8`
  - `pe_test_move_inline_str`
  - `pe_test_reference`

## Control Flow

- Most tests create a software node from static `property_entry` arrays using `fwnode_create_software_node()`, perform property-count/read operations, assert expected values or expected failures, then remove the software node.
- Integer tests validate both scalar reads and array reads, including the count behavior when reading a wider property as narrower elements.
- String tests validate single-value reads, array reads, behavior with empty strings, and count queries using `NULL` output buffers.
- Inline-storage tests call `property_entries_dup()` directly and inspect the copied property representation to ensure small payloads are stored inline while larger ones are heap-backed.
- Reference tests register a software-node group, create a third node containing reference properties, then resolve references through `fwnode_property_get_reference_args()` across scalar and array forms.

## Dependencies

- Uses KUnit and the generic property API.
- Depends directly on the software-node implementation in `sources/linux/drivers/base/swnode.c`.
- Uses `struct software_node` and `struct software_node_ref_args` conventions from the property/firmware-node stack.

## Integration Points

- This is the strongest direct validation among the listed files for the property duplication and reference-resolution paths in `swnode.c`.
- It also validates that the higher-level `fwnode_property_*` facade correctly reaches software-node backing storage.

## Risks

- The tests encode expected count semantics across type-width reinterpretation, so behavior changes in the property API can break many assertions at once.
- Inline-storage tests depend on the current size/layout policy of `struct property_entry`; if that representation changes intentionally, tests must be updated carefully.
- Reference tests assume nodes are registered before references are resolved, mirroring the runtime contract in `swnode.c`.

## Test/Build Signals

- Built when `CONFIG_DRIVER_PE_KUNIT_TEST` is enabled.
- KUnit pass results here are a direct signal for software-node property correctness.
- The Makefile disables the structleak plugin for this object, which is a build-time clue that the tests intentionally examine property storage details.
