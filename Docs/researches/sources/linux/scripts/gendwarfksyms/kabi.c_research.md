# Research: sources/linux/scripts/gendwarfksyms/kabi.c

## Purpose
`kabi.c` parses and serves stable kABI rules embedded in ELF sections for `gendwarfksyms --stable`.

## Important APIs/Data Structures
The rule section is `.discard.gendwarfksyms.kabi_rules`, version `"1"`, with four null-terminated fields: version, type, target, and value. Supported rule types are declonly, enumerator_ignore, enumerator_value, byte_size, and type_string. Public APIs include `kabi_read_rules()`, `kabi_is_declonly()`, `kabi_is_enumerator_ignored()`, `kabi_get_enumerator_value()`, `kabi_get_byte_size()`, `kabi_get_type_string()`, and `kabi_free()`.

## Control Flow
`kabi_read_rules()` returns immediately unless stable mode is enabled. It opens the ELF, finds the rule section, validates size and null termination, parses entries field by field, maps textual tags to enum values, and inserts rules into a hash table. Query functions look up by rule type and target, converting numeric values where needed.

## Dependencies
It depends on libelf/GElf APIs, string allocation helpers, hash tables, and the global `stable` option from `gendwarfksyms.c`.

## Integration Points
`dwarf.c` queries declaration, enum, and byte-size rules during DIE formatting. `types.c` queries type-string overrides during expansion and CRC calculation. Example macros in `examples/kabi.h` emit the parsed section.

## Risks
Malformed sections are fatal. Rules are keyed by exact strings, so fully qualified name drift or quoting mistakes make rules ineffective. Numeric values are parsed as unsigned decimal only.

## Test/Build Signals
Compile objects containing example kABI rules and run with `--stable --debug`; expected debug output lists parsed rules. Targeted tests should verify each rule type changes or suppresses version input as intended.
