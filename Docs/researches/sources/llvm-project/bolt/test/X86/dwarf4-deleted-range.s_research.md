# Research: sources/llvm-project/bolt/test/X86/dwarf4-deleted-range.s

## Purpose
This test verifies BOLT correctly updates DWARF DIEs that correspond to code deleted as unreachable.

## Important APIs/Data Structures
The main function has debug DIEs for `main`, an inlined `foo`, and a `DW_TAG_GNU_call_site`. The code uses labels `.Ltmp2` through `.Ltmp5` for the now-unreachable inlined call range.

## Control Flow
The source originally conditionally called `foo`, but the assembly was modified from `je` to `jmp .LBB0_2`, making the block with `puts("hi")` unreachable.

## Dependencies
It requires system Linux, `llvm-mc -dwarf-version=4`, `%clang -no-pie`, `llvm-bolt --update-debug-sections`, `llvm-dwarfdump --show-children --name=main`, and `FileCheck`.

## Integration Points
It targets BOLT's dead-code deletion and debug info repair for child DIE ranges and call-site DIE addresses.

## Risks
Deleted code can leave DIE low_pc/high_pc values pointing into removed addresses, causing invalid debug ranges or stale call-site locations.

## Test/Build Signals
The post-BOLT debug info for `main` must show the `DW_TAG_inlined_subroutine` and `DW_TAG_GNU_call_site` with `DW_AT_low_pc` equal to zero.

