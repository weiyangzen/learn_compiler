# Research: sources/libunwind/src/arm/init.h

## Purpose
This header factors the shared `ARM` cursor bootstrap logic into `common_init()`, so both local and remote initialization can establish identical register-location and cursor-state defaults.

## Important APIs/Data Structures
- `common_init(struct cursor *, unsigned use_prev_instr)` is the key inline helper.
- `c->dwarf.loc[]` is populated with `DWARF_REG_LOC(...)` entries for architecture registers.
- The helper also seeds `c->dwarf.ip`, `c->dwarf.cfa`, `sigcontext_*` fields, and general DWARF cursor flags.

## Control Flow
The helper fills the per-register location table, reads the initial PC and CFA through DWARF accessors, clears signal-context bookkeeping, and resets internal cursor flags such as `pi_valid`, `use_prev_instr`, and any previous register-state cache pointers. Callers in `Ginit_local.c` and `Ginit_remote.c` do the outer cursor wiring before delegating here.

## Dependencies
- Depends on `unwind_i.h` for register enums, cursor layout, and DWARF location macros.
- Depends on the caller having attached a valid address space or context before invoking the helper.
- Direct includes in the file: `"unwind_i.h"`.
- Locally defined functions or helpers include: `files`.

## Integration Points
- Used directly by both local and remote initializers, making it the shared bootstrap contract for the architecture port.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- Any register-enum drift or missing location here poisons every subsequent unwind operation.
- Because this code is inline and shared, mistakes duplicate across all translation units that include it.
- The listed source is 94 lines long, so review effort should be scaled to a relatively moderate implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. There is no direct test harness for the header; confidence comes from every cursor initialization path that includes it.
