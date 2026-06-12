# Research: sources/llvm-project/bolt/test/X86/dwarf4-size-0-inlined_subroutine.s

## Purpose

This test checks that BOLT handles a DWARF4 `DW_TAG_inlined_subroutine` with zero size, represented by `DW_AT_high_pc [DW_FORM_data4]` equal to zero or by equivalent low/high PC equality.

## Important APIs/Data Structures

- `DW_TAG_inlined_subroutine` describes an always-inline call to `helper`.
- `DW_AT_low_pc [DW_FORM_addr]` and `DW_AT_high_pc [DW_FORM_data4]` define the inline range.
- `.debug_loc` entries describe variable locations across ranges in the original function.
- `llvm-bolt --update-debug-sections --use-old-text` exercises debug rewriting while retaining old text layout behavior.

## Control Flow

The assembly represents optimized code for `main` with an inlined helper and weak optional call. The debug information was manually modified so the inlined subroutine's high-PC size is zero. The test runs BOLT, dumps both bolted and original debug info into one file, and uses FileCheck to ensure the zero-size inline entry remains distinguishable: one inlined subroutine has the captured low PC and zero high PC, while the later checked entry must not reuse that same low PC with zero high PC.

## Dependencies

The test depends on Linux, DWARF4 `.debug_info` and `.debug_loc`, x86_64 ELF assembly, weak symbol linkage for `may_not_exist`, `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points

This file integrates with BOLT's range handling for inline scopes. It targets corner cases where a range has no length and could be dropped, merged incorrectly, or mapped to the wrong instruction after debug-section rewriting.

## Risks

Zero-length ranges are easy to treat as invalid or absent. If BOLT normalizes away the inline DIE, changes its low-PC incorrectly, or confuses original and rewritten ranges, debugger inline attribution can become misleading. The test is also sensitive to exact `llvm-dwarfdump` formatting and the order of dumped original versus bolted debug info.

## Test/Build Signals

The combined dump must contain a `DW_TAG_inlined_subroutine` with a captured `DW_AT_low_pc [DW_FORM_addr]` and `DW_AT_high_pc [DW_FORM_data4] (0x00000000)`, followed by another inline subroutine check that does not show the same low-PC address with zero high PC.
