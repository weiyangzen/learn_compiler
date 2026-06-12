# Research: sources/linux/arch/x86/include/asm/pgtable_32_types.h

## Purpose
Selects the concrete 32-bit page-table type layout and exports the derived directory-size constants shared by higher-level x86 MM code.

## Important APIs/Data Structures
- The header chooses `pgtable-3level_types.h` for PAE kernels and `pgtable-2level_types.h` otherwise.
- `PMD_SIZE` and `PMD_MASK` only exist in the PAE branch, reflecting the fact that the PMD layer is real there and folded otherwise.
- `pgtable_l5_enabled()` is hard-wired to `0`, making it explicit that 32-bit x86 never exposes LA57.
- `PGDIR_SIZE` and `PGDIR_MASK` are the common derived top-level geometry values.

## Control Flow
Pure compile-time selection between the two 32-bit paging modes with a fixed `pgtable_l5_enabled()` answer.

## Dependencies
- Includes: none.
- Configuration gates visible in this header: `CONFIG_X86_PAE`.

## Integration Points
- Included by the common page and pgtable headers to hide the PAE/non-PAE split behind one 32-bit include surface.

## Risks
- Consumers trust these derived sizes when indexing or allocating tables, so any mismatch with the selected type header breaks core page-table math.

## Test/Build Signals
- Compile-time coverage across both PAE and non-PAE is the main signal.
