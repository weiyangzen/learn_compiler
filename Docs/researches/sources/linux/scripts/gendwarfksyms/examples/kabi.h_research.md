# Research: sources/linux/scripts/gendwarfksyms/examples/kabi.h

## Purpose
`examples/kabi.h` defines example C macros for expressing stable kABI intent to `gendwarfksyms --stable`.

## Important APIs/Data Structures
The header emits rule records into `.discard.gendwarfksyms.kabi_rules` via `___KABI_RULE()` and `__KABI_RULE()`. Public example macros include `KABI_DECLONLY`, `KABI_ENUMERATOR_IGNORE`, `KABI_ENUMERATOR_VALUE`, `KABI_BYTE_SIZE`, `KABI_TYPE_STRING`, `KABI_RESERVE`, `KABI_RESERVE_ARRAY`, `KABI_IGNORE`, `KABI_REPLACE`, `KABI_USE`, `KABI_USE2`, and `KABI_USE_ARRAY`.

## Control Flow
Most macros expand at compile time into either static rule strings or union-based field layouts. Replacement macros preserve an old placeholder member inside an anonymous struct/union while exposing new fields, with `_Static_assert` checks for size and alignment compatibility.

## Dependencies
The header depends on compiler attributes for alignment, section placement, and `__used`, with fallback definitions for userspace testing. It relies on `__COUNTER__`, token pasting, stringification, and C11 `_Static_assert`.

## Integration Points
The generated rule section is parsed by `kabi.c`. The field-name conventions using `__kabi_reserved`, `__kabi_renamed`, and `__kabi_ignored` are interpreted by `dwarf.c`.

## Risks
These macros can preserve symbol versions while actual ABI compatibility remains the user's responsibility. Incorrect size/alignment assumptions, bad fully qualified names, or type-string overrides can hide real ABI changes.

## Test/Build Signals
Compile the example users with debug info, run `gendwarfksyms --stable`, and confirm kABI rules are present in `.discard.gendwarfksyms.kabi_rules` and affect generated versions as intended.
