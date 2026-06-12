# Research: sources/linux/drivers/hid/bpf/progs/hid_report_descriptor_helpers.h

## Purpose

This header defines compact data structures used to represent parsed HID report descriptors inside HID-BPF programs. It describes collections, fields, reports, and full descriptors with fixed maximum array sizes suitable for BPF verifier constraints.

## Important APIs/Data Structures

- `HID_MAX_COLLECTIONS`, `HID_MAX_FIELDS`, and `HID_MAX_REPORTS` bound descriptor representation sizes.
- `enum hid_rdesc_field_type` distinguishes variable, array, and constant fields.
- `struct hid_rdesc_collection` stores usage page, usage ID, and collection type.
- `struct hid_rdesc_field` stores bit range, usage data, logical min/max, flags, and the collection ancestry for one field. For variable fields it has a single `usage_id`; for array fields it has usage minimum/maximum.
- `struct hid_rdesc_report` stores report ID, report bit size, field count, and up to 64 fields.
- `struct hid_rdesc_descriptor` stores counts and fixed arrays for input, output, and feature reports.

## Control Flow

The header contains no executable logic. It defines packed structs that other helper code can traverse and inspect. Iteration and bit extraction over these structures are implemented in `hid_bpf_helpers.h`.

## Dependencies

The header includes `vmlinux.h` for fixed-width kernel integer types. It locally defines `__packed` and `__maybe_unused` when they are not already present, keeping the structures layout-stable across include contexts.

## Integration Points

`hid_bpf_helpers.h` includes this header and provides iterators such as `hid_bpf_for_each_input_report()` and `hid_bpf_for_each_field()` for these structures. HID-BPF programs that parse descriptors can use the structs to reason about report IDs, field bit offsets, usages, flags, and collections without manually walking raw descriptor bytes.

## Risks

The fixed limits can truncate or reject complex descriptors if parser code populating these structures sees more reports, fields, or collections than allowed. Packed layout is important for BPF and ABI stability, but packed access may require care on architectures with alignment constraints. The `flags.is_volatile` comment says it is not populated and always zero, so consumers must not infer output/feature volatility from it.

## Test/Build Signals

Build validation should confirm the packed structs compile in BPF programs and match consumers in helper code. Functional validation should parse representative HID descriptors and check report counts, field bit ranges, usage IDs/ranges, logical limits, and collection ancestry against expected decoded descriptor contents.
