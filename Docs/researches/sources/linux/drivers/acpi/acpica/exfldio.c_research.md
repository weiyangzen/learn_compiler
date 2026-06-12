# Research: sources/linux/drivers/acpi/acpica/exfldio.c

## Purpose
`exfldio.c` contains the low-level field I/O algorithms for AML field units. It validates region bounds, performs raw datum reads/writes against buffer, region, bank, and index fields, applies update rules, and packs or unpacks arbitrarily aligned bitfields into caller buffers.

## Important APIs and data structures
- `acpi_ex_access_region()`
- `acpi_ex_write_with_update_rule()`
- `acpi_ex_extract_from_field()`
- `acpi_ex_insert_into_field()`
- Internal helpers: `acpi_ex_setup_region()`, `acpi_ex_field_datum_io()`, `acpi_ex_register_overflow()`
- Key fields in `common_field`: `region_obj`, `base_byte_offset`, `access_byte_width`, `bit_length`, `start_field_bit_offset`, `field_flags`.

## Control flow
`acpi_ex_setup_region()` validates that the backing object is a region, checks the space ID, lazily evaluates region arguments, skips direct linear validation for SMBus/GSBus/IPMI spaces, and otherwise ensures the requested datum fits inside the region. In slack mode it permits boundary-rounded accesses; otherwise it returns `AE_AML_REGION_LIMIT`.

`acpi_ex_access_region()` computes the physical region offset as `base_byte_offset + field_datum_byte_offset` and delegates the actual I/O to `acpi_ev_address_space_dispatch()` using the field’s access width in bits.

`acpi_ex_field_datum_io()` demultiplexes by field kind:
- buffer fields copy bytes directly to or from the backing buffer,
- bank fields validate bank-register width, write the bank selector through `acpi_ex_insert_into_field()`, then fall through to region access,
- region fields call `acpi_ex_access_region()`,
- index fields validate the index register, write the effective offset into the index register, then read or write the data register via field extraction/insertion.

`acpi_ex_write_with_update_rule()` merges caller data with current field contents according to preserve/write-as-ones/write-as-zeros rules before emitting a datum write.

The two big bit-manipulation routines implement field packing:
- `acpi_ex_extract_from_field()` repeatedly reads datums, shifts away starting bit offsets, merges adjacent datums when a field crosses access-width boundaries, masks tail bits, and copies the result into the caller buffer.
- `acpi_ex_insert_into_field()` pads short input buffers if necessary, splits the caller buffer into datums, shifts and merges across boundaries, applies masks, and writes each datum using `acpi_ex_write_with_update_rule()`.

## Dependencies
- Dispatcher helpers for buffer-field and region-argument evaluation.
- Address-space dispatch from the events/region layer.
- Field recursion into `acpi_ex_extract_from_field()` and `acpi_ex_insert_into_field()` for bank/index register programming.

## Integration points
- `exfield.c` is the typed wrapper above these raw algorithms.
- Region handlers installed via `evxfregn.c` are the endpoint for region-backed accesses.
- Bank/index fields depend on other field objects as their selector/data registers.

## Risks
- The algorithms mutate `access_byte_width` down to `sizeof(u64)` in some paths, so assumptions about wider datum processing are intentionally truncated.
- Index/bank selector overflow is treated as a serious AML coding error.
- Update-rule correctness is essential; a preserve-rule bug would corrupt unrelated bits in shared registers.

## Test/build signals
- High-value signals include correct extraction/insertion for unaligned multi-datum fields, proper bank/index selector programming, expected `AE_AML_REGION_LIMIT` behavior on out-of-range accesses, and visible update-rule effects on partially covered datums.
