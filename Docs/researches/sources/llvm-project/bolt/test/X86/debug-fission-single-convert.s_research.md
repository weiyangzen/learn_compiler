# Research: sources/llvm-project/bolt/test/X86/debug-fission-single-convert.s

## Purpose
This test checks BOLT split-DWARF debug fission support when `--always-convert-to-ranges=true` forces low/high PC data in the DWO output to become ranges.

## Important APIs/Data Structures
The source-level functions are `doStuff`, `doStuff2`, and `main`. The test observes `.dwo` debug info, `.debug_ranges`, `.debug_addr`, `DW_AT_ranges`, and `DW_FORM_sec_offset`.

## Control Flow
The embedded C++ has a branch in `doStuff`, a simple increment in `doStuff2`, and `main` calling `doStuff`. BOLT reorders blocks in reverse while updating debug sections.

## Dependencies
It requires system Linux, `llvm-mc -g --split-dwarf-file`, `%clangxx`, linker GC/script inputs from `Inputs`, `llvm-bolt`, `llvm-dwarfdump`, and `FileCheck`.

## Integration Points
It integrates BOLT's `--update-debug-sections`, external DWO writing through `--dwarf-output-path`, address table rewriting, and range conversion.

## Risks
DWO address indexes and ranges can become inconsistent after block reordering. Forced range conversion must not produce invalid DIE references or unreadable DWO files.

## Test/Build Signals
The test expects no DWARF unit warning, DWO subprograms with `DW_AT_ranges` offsets `0x0`, `0x20`, and `0x40`, and a `.debug_addr` table starting at `0x601000`.

