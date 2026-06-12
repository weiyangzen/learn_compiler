# Research: sources/llvm-project/lldb/unittests/Symbol/TestDWARFCallFrameInfo.cpp

## Purpose
This file tests `DWARFCallFrameInfo` parsing for `.eh_frame` and `.debug_frame` data and verifies conversion into LLDB `UnwindPlan` rows. It also covers invalid CIE marker handling and DWARF32/DWARF64 CFI edge cases.

## Important APIs/Data Structures
Primary APIs are `DWARFCallFrameInfo::GetUnwindPlan`, `SectionList::FindSectionByType`, `Module::FindFirstSymbolWithNameAndType`, and `UnwindPlan::Row` mutation helpers. The expected rows use x86_64 DWARF register numbers from `RegisterContext_x86`, including CFA register-plus-offset rules and saved register locations. Fixtures are generated with `TestFile::fromYaml`.

## Control Flow
The `DWARFCallFrameInfoTest` fixture initializes file-system, host, ELF object-file, and symtab symbol-file subsystems. `TestBasic` builds an ELF fixture with `.text`, `.eh_frame`, `.debug_frame`, and symbols for three functions; it selects the requested CFI section, parses an unwind plan for a symbol address, and compares three rows against expected CFA/RIP/RBP rules. `TestValOffset` creates an artificial `.debug_frame` with `DW_CFA_val_offset` and verifies LLDB marks RBP as a value reconstructed from CFA rather than memory at CFA. Invalid FDE tests feed CIE ID values in FDE slots for DWARF32 and DWARF64 and expect no plan. Valid marker tests ensure `.eh_frame`, DWARF32 `.debug_frame`, and DWARF64 `.debug_frame` CIE markers still produce plans.

## Dependencies
The file depends on the ELF object-file plugin, symtab symbol-file plugin, LLDB `Module`, `Section`, `Symbol`, `DWARFCallFrameInfo`, `UnwindPlan`, `StreamString`, LLVM test error helpers, and gmock matchers. All binary inputs are inline YAML ELF descriptions.

## Integration Points
This suite connects object-file section discovery, symbol lookup, CFI decoding, relocation-aware debug-frame parsing, and LLDB unwind-plan consumers. It is especially relevant to stack unwinding correctness for both runtime `.eh_frame` and debug-info `.debug_frame`.

## Risks
CFI bytes are dense and easy to misread when modified. DWARF32 vs DWARF64 marker semantics differ, and confusing CIE IDs with FDE CIE offsets can lead to invalid plans or parser assertions. Register-location equality relies on exact row semantics, so small changes in unwind modeling can cause broad failures.

## Test/Build Signals
Passing tests indicate that basic x86_64 frame setup is decoded from DWARF v3, DWARF v4, and EH formats; `DW_CFA_val_offset` is represented correctly; invalid FDE CIE marker values are rejected; and valid CIE marker forms still permit unwind-plan creation.
