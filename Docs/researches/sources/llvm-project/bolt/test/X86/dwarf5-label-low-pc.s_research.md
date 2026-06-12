# Research: sources/llvm-project/bolt/test/X86/dwarf5-label-low-pc.s

## Purpose

This test verifies that BOLT correctly handles `DW_AT_low_pc` encoded as `DW_FORM_addrx` on `DW_TAG_label` DIEs. The source model is a simple `goto` program with labels `LABEL1` and `LABEL2`.

## Important APIs and Data Structures

- The lit script uses `llvm-mc`, `%clang`, `llvm-bolt --update-debug-sections`, `llvm-dwarfdump --debug-info`, `llvm-dwarfdump --debug-addr`, `llvm-objdump -d`, and FileCheck.
- The important DWARF DIEs are a compile unit, `DW_TAG_subprogram` for `main`, a local variable, two `DW_TAG_label` entries, and a base type.
- The label abbreviation includes `DW_AT_name`, `DW_AT_decl_file`, `DW_AT_decl_line`, and `DW_AT_low_pc` with `DW_FORM_addrx`.
- The `.debug_addr` table is central because label addresses are represented as indexed address-table entries before and after BOLT.

## Control Flow

The precheck confirms the input labels use address-index values 1 and 2. After BOLT, the test dumps the rewritten address table, debug info, and disassembly into one file. FileCheck captures two nonzero post-BOLT label addresses, expects the labels to reference address-index values 2 and 3, and confirms both captured addresses correspond to the expected instruction bytes in the final disassembly.

## Dependencies

- Requires Linux, x86_64 ELF, DWARF v5 address tables, and LLVM objdump/dwarfdump formatting.
- Depends on BOLT's ability to add or remap address-table entries while preserving label DIE address semantics.
- The machine-code check expects the label target bytes `8b 45 f8` at the rewritten addresses.

## Integration Points

This file connects BOLT's address-table updater with non-subprogram DIE address attributes. Labels are less common than function/range DIEs, so the test ensures the generic `DW_AT_low_pc` rewrite path also applies to `DW_TAG_label`.

## Risks

- BOLT could update function low PCs but miss label low PCs, leaving stale `addrx` references.
- Address-table index insertion can shift existing indexes; the test explicitly checks the new indexes and their resolved values.
- If instruction layout changes, the disassembly-byte assertions may need a deliberate refresh.

## Test and Build Signals

The pass signal is that `PRECHECK` sees two label DIEs with `DW_FORM_addrx`, and `POSTCHECK` sees rewritten `.debug_addr` entries, label low PCs using indexes 2 and 3, and matching disassembly at both captured addresses.
