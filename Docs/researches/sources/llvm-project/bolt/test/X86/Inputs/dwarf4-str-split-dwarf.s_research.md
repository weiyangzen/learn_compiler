# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-str-split-dwarf.s

## Purpose
This assembly fixture models two DWARF v4 split-DWARF translation units, one for `main.cpp` and one for `helper.cpp`, with split string sections. It is intended to exercise BOLT handling of `.debug_str.dwo` and `.debug_str_offsets.dwo` across more than one compilation unit contribution.

## Important APIs/Data Structures
The executable symbols are `main` and `_Z9getReturnv`. The relevant debug structures are two skeleton compile units in `.debug_info`, two split compile units in `.debug_info.dwo`, two `.debug_str.dwo` contributions, two `.debug_str_offsets.dwo` tables, and address tables in `.debug_addr`. Each skeleton CU records `DW_AT_GNU_dwo_name`, a distinct `DW_AT_GNU_dwo_id`, low/high PC attributes, and `DW_AT_GNU_addr_base`.

## Control Flow
The runtime functions are intentionally minimal: `main` has line information for returning `getReturn()` but the assembly body is reduced to a `retq`; `_Z9getReturnv` similarly returns directly. The debug-info flow has each skeleton CU pointing to its own split `.dwo` payload, where the subprogram DIE, return type, strings, and address-index references are encoded.

## Dependencies
The file depends on DWARF v4 GNU split-DWARF forms, especially `DW_FORM_GNU_str_index` and `DW_FORM_GNU_addr_index`. It also depends on section concatenation behavior for repeated `.debug_abbrev`, `.debug_info`, `.debug_str`, `.debug_str.dwo`, `.debug_str_offsets.dwo`, `.debug_addr`, and `.debug_line` contributions in a single assembly file.

## Integration Points
BOLT debug-info rewriting should preserve the association between each skeleton CU and its split CU by matching `DW_AT_GNU_dwo_id` and should keep per-unit string-offset bases consistent. This file is a compact input for tests that checks split-DWARF string offset rewriting when multiple units contribute to the same logical sections.

## Risks
Because both translation units reuse local label names such as `.Ldebug_info_start0`, assembler scoping and contribution ordering matter. Any change in string table layout must be reflected in the `.debug_str_offsets.dwo` entries. The short runtime code also means debug consumers rely almost entirely on encoded DWARF correctness rather than rich executable behavior.

## Test/Build Signals
Assembly should succeed and `llvm-dwarfdump --debug-info --debug-str-offsets` should show two skeleton CUs and two split CUs with distinct DWO IDs. A BOLT test should signal success by preserving readable `main`, `getReturn`, `int`, producer, source-file, and DWO-name strings after rewriting.
