# Research: sources/llvm-project/llvm/include/llvm/DWARFLinker/AddressesMap.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DWARFLinker/AddressesMap.h`
Purpose: abstract interface for mapping source DWARF addresses/relocations to live linked addresses during DWARF linking.

Key symbols/config: virtual APIs for relocation validity, expression/subprogram adjustment lookup, relocation application/preservation, unit-offset updates, optional install-name and assembly-range support. `getVariableRelocAdjustment` is implemented here and parses `DW_AT_location` `exprloc` blocks, checking for address-bearing DWARF ops including `DW_OP_addr`, `DW_OP_addrx`, `DW_OP_constx`, and TLS-adjacent constants. Dependencies/integration: core dependency of both classic and parallel DWARF linkers. Risks/study notes: loclist-class attributes are explicitly unsupported in this helper; it returns both “has address op” and optional live relocation, which callers must interpret carefully.
