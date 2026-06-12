# Research: sources/llvm-project/bolt/test/X86/dwarf4-label-low-pc.s

## Purpose

This test checks that BOLT correctly handles `DW_AT_low_pc [DW_FORM_addr]` attributes on `DW_TAG_label` DIEs when updating DWARF4 debug sections.

## Important APIs/Data Structures

- `DW_TAG_label` DIEs describe source labels `LABEL1` and `LABEL2`.
- `DW_AT_low_pc [DW_FORM_addr]` records the machine address associated with each label.
- `llvm-bolt --update-debug-sections` rewrites addresses after binary processing.
- `llvm-dwarfdump --debug-info` and `llvm-objdump -d` are combined so FileCheck can relate rewritten label addresses to actual instructions.

## Control Flow

The input program emits a `main` function with conditional gotos to two labels, then manually authored DWARF for the compile unit, subprogram, local variable, labels, and base type. The precheck confirms both label DIEs use address-form `DW_AT_low_pc`. After BOLT rewrites debug sections, the postcheck captures the rewritten low-PC addresses and verifies both addresses correspond to `8b 45 f8` instructions in the bolted disassembly.

## Dependencies

The test depends on Linux, x86_64 ELF assembly, DWARF4 line and info sections, `llvm-mc`, `%clang`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-objdump`, and `FileCheck`.

## Integration Points

The file exercises BOLT's address translation for DIE attributes outside the common compile-unit and subprogram cases. It integrates with debug-info rewriting for label DIEs and with BOLT's mapping between original symbols/basic blocks and output instruction addresses.

## Risks

The disassembly byte-pattern check assumes the label low-PCs still map to the expected load instruction encoding. Code layout, instruction selection, or disassembly formatting changes could require updating the expected bytes. If DWARF label handling regresses, labels may retain stale addresses or be omitted from address rewriting.

## Test/Build Signals

The pre-BOLT dump must show two DWARF4 `DW_TAG_label` entries with `DW_AT_low_pc [DW_FORM_addr]`. The post-BOLT dump must show nonzero rewritten addresses, and the appended objdump must show both captured addresses landing on the expected `movl -8(%rbp), %eax` instruction bytes.
