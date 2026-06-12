# Research: sources/llvm-project/lld/test/ELF/debug-names-type-units.s

## Purpose
Tests `.debug_names` behavior when inputs contain DWARF type units, which lld warns are not implemented, while still producing usable CU-based name indexes.

## Important APIs/Data Structures
Split-file fixture creates `a.tu.s`, `a.foreign-tu.s`, and `b.s` from C++ structs, with local/foreign type units, COMDAT `.debug_info`, `DW_IDX_type_unit`, `DW_IDX_die_offset`, and `DW_IDX_compile_unit`.

## Control Flow
The test links a local type-unit object with `b.o`, checks the warning and resulting name entries, then repeats with a foreign/split-dwarf type-unit object and checks adjusted CU offsets.

## Dependencies
Requires x86, `split-file`, `llvm-mc`, `ld.lld`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points
Covers lld's current limitation around type units, warning emission, CU offset remapping, and partial preservation of type-related name entries.

## Risks
Type-unit support gaps must remain explicit; silent misindexing would give debuggers incorrect type lookup results.

## Test/Build Signals
Both links warn that type units are not implemented, report local/foreign TU counts as zero, show CU count 2, and contain the checked `t1` entries/offsets.
