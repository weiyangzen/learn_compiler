# Research: sources/linux/arch/arm64/kernel/pi/pi.h

## Purpose
- Defines shared declarations and relocation-safe pointer helpers for arm64 position-independent early boot code.
- Centralizes interfaces used by the `pi/` startup objects before the full kernel environment is available.

## Important APIs/Data Structures
- `prel64_t`, `PREL64(...)`, and `prel64_pointer(...)`: represent and decode place-relative 64-bit references stored in `.init.rodata.prel64`.
- `prel64_to_pointer()`: converts a PREL64 offset into a usable pointer, returning `NULL` for zero offsets.
- Declares early-boot services such as `kaslr_early_init()`, `relocate_kernel()`, `scs_patch()`, `map_range()`, and init page-table helpers.

## Control Flow
- This header has no runtime control flow; it shapes how PI objects encode static references and call one another.
- Callers use PREL64 unions instead of raw absolute pointers so relocation can happen safely before fixups are applied.

## Dependencies
- Depends on basic kernel and MMU types from `linux/types.h` and surrounding arm64 headers included by users.
- Expects matching linker treatment for `.init.rodata.prel64` and runtime relocation support in `relocate.c` and `relacheck.c`.

## Integration Points
- Included by multiple files in `arch/arm64/kernel/pi/` to share boot-time ABI and symbol declarations.
- Bridges KASLR, relocation, shadow call stack patching, and early page-table construction code.

## Risks
- PREL64 use is only safe when all producers and consumers agree on section placement and relocation semantics.
- Stale declarations here would break early boot in ways that are hard to debug because no normal kernel services exist yet.

## Test/Build Signals
- Build signal is indirect: `relacheck.c` explicitly validates `.rodata.prel64` usage and rewrites ABS64 relocations there to PREL64.
- The file itself is header-only and has no standalone tests.

