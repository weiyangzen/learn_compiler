# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-loclists.s

## Purpose

This test checks that BOLT correctly rewrites DWARF5 `.debug_loclists` data that is referenced through `DW_FORM_loclistx`.

## Important APIs/Data Structures

- `.debug_loclists` contains a DWARF5 header, one offset entry, and a location list using `DW_LLE_offset_pair` entries.
- `DW_AT_loclists_base [DW_FORM_sec_offset]` points at the location-list offset table.
- `DW_AT_location [DW_FORM_loclistx]` on a variable selects indexed loclist `0x0`.
- `.debug_addr` supplies address table entries used to resolve rewritten ranges.
- BOLT adds or preserves `DW_AT_rnglists_base` in the postcheck context.

## Control Flow

The assembly models optimized `use` and `main` functions where variable `x` moves between registers across two ranges. The location list encodes those ranges as offsets relative to the function address. The test first confirms the original CU loclists base and indexed variable location. After BOLT updates debug sections, it dumps `.debug_addr` and `.debug_info`, captures a rewritten address, and checks that the variable location list resolves to two contiguous address ranges with the expected register expressions.

## Dependencies

The test depends on Linux, DWARF5 `.debug_loclists`, `.debug_addr`, loclist-index forms, x86_64 ELF assembly, `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points

This file integrates with BOLT's variable-location rewriting for DWARF5. It connects address table remapping, loclist base preservation, range-list base emission, and DIE attribute decoding for optimized code.

## Risks

Location lists combine base addresses, offsets, and indexed references, so a mismatch in any table can produce valid-looking but wrong variable ranges. The test's range arithmetic assumes the rewritten address sequence remains stable enough for the checked `ADDR`, `ADDR + 0x3`, and `ADDR + 0x4` relationships.

## Test/Build Signals

The precheck must show DWARF5 `DW_AT_loclists_base (0x0000000c)` and a variable `DW_AT_location [DW_FORM_loclistx]` with loclist `0x00000010`. The postcheck must show address-table entries, the same loclists base, a rnglists base, and two resolved variable ranges spanning `ADDR..ADDR+3` and `ADDR+3..ADDR+4`.
