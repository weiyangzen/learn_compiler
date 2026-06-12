# Research: sources/libunwind/src/arm/Gex_tables.c

## Purpose
This file implements ARM EXIDX support: reading compact unwind records, decoding the bytecode, and attaching the resulting unwind information to the cursor or proc-info structures.

## Important APIs/Data Structures
- `prel31_read()`, `arm_exidx_apply_cmd()`, `arm_exidx_decode()`, and `arm_exidx_extract()` are the core decode helpers.
- `arm_phdr_cb()` and `arm_put_unwind_info()` integrate EXIDX data with higher-level proc-info discovery.
- The file works with compact table entries, prel31 relocations, and libunwind DWARF cursor state.

## Control Flow
The code reads EXIDX table entries, resolves prel31-encoded references, extracts compact bytecode into a temporary buffer, decodes each unwind command into DWARF-style cursor updates, and also provides integration helpers that locate unwind tables through program headers and publish the resulting proc-info.

## Dependencies
- Depends on `libunwind_i.h` and the ARM EXIDX declarations in `ex_tables.h`.
- Depends on ELF/program-header discovery and shared libunwind proc-info structures even though those helpers are not implemented in this file.
- Direct includes in the file: `"libunwind_i.h"`.
- Locally defined functions or helpers include: `prel31_read`, `prel31_to_addr`, `arm_exidx_apply_cmd`, `arm_exidx_decode`, `arm_exidx_extract`, `arm_search_unwind_table`, `tdep_search_unwind_table`, `arm_phdr_cb`, `arm_find_proc_info2`, `arm_find_proc_info`, ....

## Integration Points
- `Gstep.c` prefers EXIDX unwinding and calls into these decode helpers on ARM before trying DWARF or frame-chain fallback.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- Compact-table decoding is bit-level ABI work, so small mistakes create silent stack corruption rather than obvious failures.
- Because EXIDX can override other metadata sources, bad table interpretation here can mask otherwise usable DWARF information.
- The listed source is 561 lines long, so review effort should be scaled to a relatively large implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. This file is normally validated only through ARM unwind integration coverage, especially binaries that rely on `.ARM.exidx` instead of DWARF.
