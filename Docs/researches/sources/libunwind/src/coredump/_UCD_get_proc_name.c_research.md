# Research: sources/libunwind/src/coredump/_UCD_get_proc_name.c

## Purpose
Implements symbol-name lookup for coredump-backed instruction pointers by mapping the relevant ELF image and searching its symbol tables.

## Important APIs/Data Structures
The helper `_get_text_offset()` scans program headers inside a mapped ELF image to find the executable `PT_LOAD` offset. `elf_w(CD_get_proc_name)()` performs the actual name lookup, and `_UCD_get_proc_name()` dispatches to the 32-bit or 64-bit instantiation.

## Control Flow
The implementation clears any prior `edi` image, maps the ELF image covering the requested IP, computes a text-relative IP by subtracting the mapped virtual base and adding the executable segment offset, then calls `elf_w(get_proc_name_in_image)()`. Architecture-width selection is compile-time through `UNW_ELF_CLASS`.

## Dependencies
Depends on the coredump image mapper, generic ELF symbol helpers, `_UCD_internal.h`, and system ELF definitions.

## Integration Points
Serves as the `.get_proc_name` accessor for coredump unwinding. It complements `_UCD_find_proc_info()` by resolving names even when unwind metadata is already cached elsewhere.

## Risks
The text-offset heuristic assumes the first executable `PT_LOAD` reflects symbol-address layout. Stripped binaries or unusual segment arrangements can degrade name accuracy.

## Test/Build Signals
Runtime validation should include symbol lookup in executable and shared-library frames, 32-bit and 64-bit builds, and binaries with separate debug data.
