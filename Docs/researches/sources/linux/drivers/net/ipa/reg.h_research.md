# Research: sources/linux/drivers/net/ipa/reg.h

## Purpose

This header provides the generic register descriptor model used by IPA and GSI version-specific register tables. It centralizes offset, stride, field-mask, and field encode/decode helpers.

## Important APIs/Data Structures

- `struct reg` describes one register: offset, optional stride, field count, field-mask array, and register name.
- `struct regs` describes a hardware register set as an indexed array of `struct reg` pointers.
- `REG`, `REG_STRIDE`, `REG_FIELDS`, and `REG_STRIDE_FIELDS` define static register descriptors consistently.
- `reg()` fetches a descriptor by ID with range checking.
- `reg_fmask()`, `reg_bit()`, `reg_field_max()`, `reg_encode()`, and `reg_decode()` operate on register fields.
- `reg_offset()` and `reg_n_offset()` compute simple and parameterized register offsets.

## Control Flow

- Version-specific register files build static `struct reg` objects and a `struct regs` export.
- Runtime IPA/GSI code fetches descriptors by register ID, encodes bitfields with `reg_encode()`, reads/writes MMIO at `reg_offset()` or `reg_n_offset()`, and decodes fields as needed.
- Helper functions warn and return zero/null on invalid IDs, invalid fields, or non-single-bit use of `reg_bit()`.

## Dependencies

- Linux helpers from `array_size.h`, `bits.h`, `bug.h`, `log2.h`, and `types.h`.
- Version-specific IPA/GSI register ID and field ID enums are declared in headers that include this model.

## Integration Points

- Used by all IPA register descriptor files and GSI register descriptor files.
- Used by IPA table, endpoint, interrupt, power, and command code for hardware-safe field access.
- The `name` field supports diagnostics when descriptors are inspected or reported.

## Risks

- Field IDs must align with the initializer indices in each version file; a mismatch returns wrong masks with no type-level protection.
- `reg_bit()` requires a power-of-two mask and warns if used on multi-bit fields.
- Invalid descriptor access degrades to zero offsets or masks, which prevents crashes but can obscure a broken register table until warnings are reviewed.
- Version-specific stride mistakes affect all parameterized endpoint/channel register accesses.

## Test/Build Signals

- Build signal is successful compilation of all register descriptor tables using the macros.
- Runtime signals include absence of `WARN()` messages from invalid register IDs, field IDs, or non-bit masks.
- Hardware validation should read/write representative simple and strided registers across IPA/GSI versions.
