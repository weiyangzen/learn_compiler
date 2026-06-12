# Research: sources/llvm-project/bolt/test/X86/dwarf5-dwoid-no-dwoname.s

## Purpose

This test verifies BOLT's handling of broken split-DWARF skeleton units: a CU can carry a DWO ID but lack `DW_AT_dwo_name` or `DW_AT_GNU_dwo_name`. BOLT should diagnose the broken CU and remove it from the rewritten output while preserving valid skeleton units.

## Important APIs and Data Structures

- The lit script creates a temporary directory, assembles with `-split-dwarf-file=main.dwo`, links with `-gsplit-dwarf`, runs `llvm-bolt -update-debug-sections`, and checks stderr/stdout plus post-BOLT `.debug_info`.
- The file contains multiple `DW_TAG_skeleton_unit` entries in DWARF v5 `.debug_info`.
- One skeleton unit has a valid `DW_AT_dwo_name`; another has DWO ID `0x0` and omits the DWO-name attribute, which is the intentionally broken case.
- The important attributes include `DW_AT_dwo_name`, `DW_AT_GNU_pubnames`, `DW_AT_addr_base`, `DW_AT_rnglists_base`, `DW_AT_abstract_origin`, and range-list references.

## Control Flow

BOLT reads the linked split-DWARF executable and detects the malformed skeleton CU. The `PRECHECK` path expects a `BOLT-ERROR` identifying a broken DWARF CU at offset `0x3e`, including the missing DWO-name reason. A second dwarfdump checks that the rewritten binary contains one valid skeleton unit with a `.dwo` name, then no additional skeleton unit.

## Dependencies

- Depends on split-DWARF assembly/linking behavior, temporary-directory lit substitution, and x86_64 ELF.
- Requires BOLT debug-section updating and error reporting.
- Uses DWARF v5 skeleton units and range/address table sections.

## Integration Points

This test exercises BOLT's split-DWARF validation during debug-section rewriting. It connects CU discovery, DWO identity validation, diagnostic emission, and output filtering of broken debug units.

## Risks

- Silently retaining malformed skeleton units can break downstream DWARF consumers that try to locate a missing `.dwo`.
- Removing too much debug info can drop valid skeleton units adjacent to the malformed one.
- The diagnostic includes a concrete CU offset, so changes to the handcrafted debug-info layout may require coordinated updates.

## Test and Build Signals

The pass signal has two parts: BOLT emits the expected `BOLT-ERROR: broken DWARF found...missing DW_AT_dwo_name / DW_AT_GNU_dwo_name`, and the post-BOLT `.debug_info` dump contains exactly the valid skeleton-unit pattern with a `.dwo` name and no second `DW_TAG_skeleton_unit`.
