# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf5-str-split-dwarf.s

## Purpose
This assembly input models DWARF5 split-DWARF string handling for two translation units in one source file. The first half emits `main`; the second emits `_Z9getReturnv`. Both carry skeleton compile units and `.dwo` payloads so BOLT tests can verify that `DW_FORM_strx` and string-offset bases are preserved when split-DWARF debug information is rewritten.

## Important APIs/Data Structures
The runtime symbols are `main` and `_Z9getReturnv`. Each unit has a skeleton `.debug_info` contribution, `.debug_str_offsets`, `.debug_str`, `.debug_str_offsets.dwo`, `.debug_str.dwo`, `.debug_info.dwo`, `.debug_abbrev.dwo`, `.debug_addr`, and `.debug_line` label. The debug records use `DW_AT_dwo_name`, `DW_AT_str_offsets_base`, `DW_AT_addr_base`, indexed string forms, and address-index forms, making the string-offset tables the central data structure.

## Control Flow
Both functions are minimal return-style functions. The functional control flow is not the test target; the important control path is a debugger or BOLT reader resolving a skeleton CU, applying its string-offset base, switching to `.dwo` string tables, and decoding DIE names through `DW_FORM_strx*` entries rather than direct string offsets.

## Dependencies
The fixture depends on DWARF5 split-DWARF section names and semantics, x86-64 ELF assembly, compact C++ symbol naming, and line/address table relocation handling. It does not depend on other listed inputs for correctness, though tests may assemble it as part of a broader debug-info suite.

## Integration Points
This file integrates with BOLT code that reads and rewrites `.debug_str_offsets`, `.debug_str_offsets.dwo`, and corresponding DIE references. It is useful for catching cases where BOLT updates code addresses but accidentally loses or mis-bases split-DWARF string references.

## Risks
The two translation-unit chunks reuse local label names after section changes, so edits must respect assembler local-label scoping. Any change to `.debug_str.dwo` ordering requires synchronized changes to both `.debug_str_offsets.dwo` and DIE string-index operands. Because the test is about strings, replacing indexed forms with direct forms would reduce coverage.

## Test/Build Signals
A good build signal is that both `main` and `_Z9getReturnv` assemble into one object with DWARF5 skeleton and `.dwo` sections. A good validation signal is debug dumping that resolves compile-unit names, DWO names, producer strings, and function names through indexed string forms without malformed-offset diagnostics.
