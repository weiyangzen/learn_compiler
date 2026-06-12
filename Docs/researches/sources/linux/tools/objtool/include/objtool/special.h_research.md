# Research: sources/linux/tools/objtool/include/objtool/special.h

## Purpose
Defines objtool's representation of special runtime-patched sections such as alternatives, jump tables, exception tables, and switch tables.

## Important APIs/Data Structures
- `C_JUMP_TABLE_SECTION` names the C jump table section.
- `struct special_alt` captures one special alternative entry: original/new sections and offsets, lengths, feature bits, jump/nop mode, and key addend.
- `special_get_alts()` parses ELF special sections into a list of `special_alt` records.
- Architecture hooks include `arch_handle_alternative()`, `arch_support_alt_relocation()`, `arch_find_switch_table()`, and `arch_cpu_feature_name()`.

## Control Flow
Generic parsing fills `special_alt` records from relocation-backed special sections. Architecture hooks can adjust or validate entries before the checker integrates them into instruction control-flow analysis.

## Dependencies
Includes `objtool/check.h` and `objtool/elf.h`; implementation depends on `arch/special.h` offsets and sizes.

## Integration Points
Used by `special.c` and the main checker to account for runtime patching and exception redirection when validating stack state and reachability.

## Risks
Special section formats are architecture- and ABI-sensitive. Missing relocation entries or wrong entry sizes prevent correct alternative modeling and can cause false warnings or missed validation.

## Test/Build Signals
Objtool should parse `.altinstructions`, `__jump_table`, and `__ex_table` without size/relocation errors. Architecture builds validate the hook contracts.
