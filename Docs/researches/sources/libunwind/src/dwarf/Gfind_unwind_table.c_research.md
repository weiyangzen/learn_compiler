# Research: sources/libunwind/src/dwarf/Gfind_unwind_table.c

## Purpose
Builds unwind-table descriptors from a mapped ELF object for non-local contexts such as coredump or ptrace-backed unwinding.

## Important APIs/Data Structures
Exports `dwarf_find_unwind_table(struct elf_dyn_info *edi, unw_addr_space_t as, const char *path, unw_word_t segbase, unw_word_t mapoff, unw_word_t ip)`. It populates `edi->di_cache`, optionally `edi->di_arm`, and with `CONFIG_DEBUG_FRAME` also `edi->di_debug`.

## Control Flow
The function validates the mapped ELF image, scans program headers to locate text, EH frame header, dynamic section, and ARM exidx. It computes load base and covered IP range, derives `gp` from `DT_PLTGOT` when present, parses the encoded `.eh_frame_hdr`, and records the binary-search table location in `edi->di_cache`. If ARM exidx exists, it fills `di_arm`. With debug-frame support enabled, it asks `dwarf_find_debug_frame()` to attach additional local debug metadata.

## Dependencies
Depends on `libunwind_i.h`, `dwarf_i.h`, `dwarf-eh.h`, and generic ELF helpers. It also uses local accessor logic to decode encoded pointers.

## Integration Points
Called by coredump and ptrace-style backends when they already have an ELF image mapped and need to populate an `elf_dyn_info` cache for later `dwarf_search_unwind_table()` calls.

## Risks
The code assumes `.eh_frame_hdr` uses the expected data-relative encoding and aborts in unsupported configurations rather than gracefully falling back in some cases. That makes unusual toolchain output a risk.

## Test/Build Signals
Runtime coverage should include ELF objects with standard EH headers, ARM exidx sections, static binaries lacking `PT_DYNAMIC`, and builds with `CONFIG_DEBUG_FRAME`.
