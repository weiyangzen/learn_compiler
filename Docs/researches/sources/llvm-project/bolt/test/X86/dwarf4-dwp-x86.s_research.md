# Research: sources/llvm-project/bolt/test/X86/dwarf4-dwp-x86.s

## Purpose
This split-file test checks BOLT debug updating when DWARF v4 split-DWARF data is packaged into a `.dwp` file, including an extra unindexed `.debug_line.dwo` section.

## Important APIs/Data Structures
The split inputs are `main.s` and `callee.s`. They define skeleton CUs with `DW_AT_GNU_dwo_name`, `DW_AT_GNU_dwo_id`, `DW_AT_GNU_addr_base`, and matching `.debug_info.dwo`, `.debug_abbrev.dwo`, string offsets, and address tables.

## Control Flow
`main` is a trivial return function; `_Z6calleei` in `callee.s` supplies another split-DWARF unit. The test focuses on debug packaging rather than runtime paths.

## Dependencies
It depends on `split-file`, `%clangxx -g -gdwarf-4 -gsplit-dwarf`, `llvm-dwp`, `llvm-objcopy`, `llvm-bolt -update-debug-sections`, and `FileCheck`.

## Integration Points
It exercises BOLT's DWP reader, CU index handling, contribution slicing, and resilience when a DWP section kind has no CU-index column.

## Risks
An untracked DWP section kind can make `getContribution()` return null; callers must not dereference it while processing split DWARF.

## Test/Build Signals
Both BOLT runs must complete without output matching `Assertion`, including the run after adding a synthetic `.debug_line.dwo` section.

