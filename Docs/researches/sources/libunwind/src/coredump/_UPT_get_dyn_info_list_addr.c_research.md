# Research: sources/libunwind/src/coredump/_UPT_get_dyn_info_list_addr.c

## Purpose
Implements lookup of libunwind’s dynamic unwind-info list head for UPT/coredump consumers, with a real path only on Linux IA-64.

## Important APIs/Data Structures
Exports `_UCD_get_dyn_info_list_addr()`. The internal `get_list_addr()` either scans process mappings and unwind tables on IA-64 or returns zero matches on other targets.

## Control Flow
The public function calls `get_list_addr()`, then asserts that at most one candidate was found and returns success only if the count is nonzero. On Linux IA-64, the helper iterates memory maps, maps each candidate ELF image, resolves its unwind table, and queries `_Uia64_find_dyn_list()`.

## Dependencies
Depends on `_UCD_internal.h`, `_UCD_lib.h`, and for IA-64 also on `elf64.h`, `os-linux.h`, and ptrace UPT internals.

## Integration Points
Installed as `.get_dyn_info_list_addr` in `_UCD_accessors`. Dynamic unwind registration uses this hook when static unwind tables are insufficient.

## Risks
Outside IA-64 the file intentionally does not implement remote dynamic-list discovery, so dynamic unwind support is limited. The IA-64 path also assumes map iteration and unwind-table discovery can safely inspect every mapped image.

## Test/Build Signals
Build-time coverage should confirm target-conditional branches compile. Runtime testing is only meaningful on Linux IA-64 with dynamically registered unwind info.
