# Research: sources/llvm-project/bolt/test/X86/debug-fission-single.s

## Purpose
This test checks standard BOLT debug fission support for a single split-DWARF object without forcing conversion to range lists.

## Important APIs/Data Structures
The source-level functions are `doStuff`, `doStuff2`, and `main`. The expected debug data uses `DW_AT_low_pc [DW_FORM_GNU_addr_index]`, `DW_AT_high_pc [DW_FORM_data4]`, and `.debug_addr`.

## Control Flow
The tiny C++ program branches in `doStuff`, has a simple `doStuff2`, and returns `doStuff(argc)` from `main`. BOLT reorders blocks in reverse and updates debug sections.

## Dependencies
It depends on system Linux, `llvm-mc -g --split-dwarf-file`, `%clangxx`, a linker script and assembly input from `Inputs`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points
It exercises BOLT's ability to emit updated executable debug sections and updated external `.dwo` output through `--dwarf-output-path`.

## Risks
Address indexes in the DWO can point to stale entries after rewriting, and split-DWARF unit references can become invalid if skeleton and DWO data diverge.

## Test/Build Signals
Expected output has no DWARF-unit warning, three subprogram DIEs with low-pc GNU address indexes and high-pc sizes, and `.debug_addr` containing `0x601000`.

