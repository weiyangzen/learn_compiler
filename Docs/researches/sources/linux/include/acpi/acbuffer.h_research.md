# Research: sources/linux/include/acpi/acbuffer.h

## Purpose
`acbuffer.h` defines C representations and bit extraction/construction macros for buffers returned by ACPI predefined control methods such as `_FDE`, `_GRT`, `_GTM`, `_PLD`, and `_SRT`. Its central job is to turn firmware-defined packed binary buffers into stable ACPICA-facing structures without relying on compiler-dependent C bitfield layout.

## Important APIs/data structures
Key structures are `struct acpi_fde_info`, `struct acpi_grt_info`, `struct acpi_gtm_info`, and `struct acpi_pld_info`. `_PLD` receives the most detail: `struct acpi_pld_info` is the decoded form returned by `acpi_decode_pld_buffer`, while `ACPI_PLD_GET_*` and `ACPI_PLD_SET_*` macros map each specification bit range to typed fields such as revision, RGB color, panel position, grouping, ejection, rotation, order, and revision-2 offsets.

## Control flow
This header has no executable control flow. Runtime code includes it, receives a raw method buffer, reads one or more 32-bit words, and applies the `ACPI_PLD_GET_*` macros to populate `struct acpi_pld_info`; firmware-producing or test code can apply the paired `ACPI_PLD_SET_*` macros to synthesize a packed `_PLD` buffer.

## Dependencies
The file depends on ACPICA scalar types such as `u8`, `u16`, and `u32`, plus bit helpers and masks including `ACPI_GET_BITS`, `ACPI_SET_BITS`, `ACPI_1BIT_MASK`, `ACPI_2BIT_MASK`, `ACPI_3BIT_MASK`, `ACPI_4BIT_MASK`, `ACPI_5BIT_MASK`, `ACPI_7BIT_MASK`, `ACPI_8BIT_MASK`, and `ACPI_16BIT_MASK`. It is included by `acpixf.h`, which exposes `acpi_decode_pld_buffer`.

## Integration points
The main integration point is ACPICA's public physical-location decoding API and Linux helpers such as `acpi_get_physical_device_location()` from `acpi_bus.h`. Device enumeration and connector/topology code can use `struct acpi_pld_info` fields to derive user-visible placement without parsing AML buffer bits locally.

## Risks
The bit offsets are ABI/spec-sensitive; changing a mask or offset silently misdecodes firmware data. `_PLD` revision handling is also risky because revision 1 buffers are 16 bytes and revision 2 buffers are 20 bytes. The deliberate avoidance of C bitfields is important: replacing these macros with bitfields would make layout compiler- and endian-sensitive.

## Test/build signals
Build signals are compile coverage of ACPICA and Linux ACPI users that include `acpixf.h` or call `acpi_decode_pld_buffer`. Useful tests decode known `_PLD` revision 1 and 2 byte sequences and verify every `struct acpi_pld_info` field, then round-trip with the `ACPI_PLD_SET_*` macros.
