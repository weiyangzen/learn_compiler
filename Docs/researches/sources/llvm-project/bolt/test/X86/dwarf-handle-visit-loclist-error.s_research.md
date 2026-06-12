# Research: sources/llvm-project/bolt/test/X86/dwarf-handle-visit-loclist-error.s

## Purpose
This test ensures BOLT handles errors returned while visiting DWARF location lists, specifically when `.debug_loc` has been removed from an executable that still references it.

## Important APIs/Data Structures
The functions are `_Z8doStuff2i` and `main`. Debug sections include `.debug_abbrev`, `.debug_info`, `.debug_loc`, and line/string data, with formal parameters using `DW_AT_location [DW_FORM_sec_offset]`.

## Control Flow
`doStuff2` returns `val + 3`; `main` contains inlined equivalent code. The interesting behavior is in debug metadata traversal after `llvm-objcopy --remove-section=.debug_loc`.

## Dependencies
The test requires system Linux, `llvm-mc -dwarf-version=4`, `%clang -dwarf-4`, `llvm-objcopy`, `llvm-bolt --update-debug-sections`, and `FileCheck`.

## Integration Points
It exercises BOLT's DWARF updater when location-list offsets no longer point to readable list data.

## Risks
An unhandled visit error could assert, abort debug updating, or emit malformed location data. Warning recovery must also avoid hiding later BOLT output.

## Test/Build Signals
BOLT output must contain two `BOLT-WARNING: empty location list detected at` lines followed by normal `BOLT:` output.

