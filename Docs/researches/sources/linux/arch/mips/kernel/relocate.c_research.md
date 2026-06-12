# Research: sources/linux/arch/mips/kernel/relocate.c

## Purpose
This file implements boot-time kernel relocation and MIPS KASLR support. It can copy the kernel image to a new address, apply relocation records, relocate exception tables and optional DT data, and report the final relocation offset.

## Important APIs/data structures
- Weak platform hooks: `plat_post_relocation()`, `plat_fdt_relocated()`, and `plat_get_fdt()`.
- Relocation helpers: `apply_r_mips_64_rel`, `apply_r_mips_32_rel`, `apply_r_mips_26_rel`, `apply_r_mips_hi16_rel`, `reloc_handler`, `do_relocations`, `relocate_exception_table`.
- KASLR helpers: `rotate_xor`, `get_random_boot`, `kaslr_disabled`, `determine_relocation_address`, `update_kaslr_offset`.
- Main entry: `relocate_kernel()`.
- Panic reporting hook: `show_kernel_relocation()` via `kernel_location_notifier`.

## Control flow
`relocate_kernel()` gathers command-line and optional FDT state, computes kernel and BSS sizes, selects a relocation destination, validates it, and computes the offset. If relocation is needed, it may move the FDT out of the target range, copies the kernel image, applies recorded relocations, syncs the instruction cache, relocates the exception table, copies `.bss`, runs platform post-relocation fixups, updates the current thread pointer to the relocated image, and returns the relocated `start_kernel` entry point. A panic notifier later reports the relocation offset and relocated section bases if KASLR moved the image.

## Dependencies
The file depends on linker-provided relocation tables and section symbols, cache sync primitives, early firmware command-line handling, optional FDT helpers, and the panic notifier chain. KASLR behavior also depends on boot entropy sources and command-line parsing.

## Integration points
It sits directly in the boot path before `start_kernel()`, and it interfaces with platform code through weak hooks for FDT handling and post-relocation fixups. `setup.c` consumes the stored `__kaslr_offset` later as part of general architecture state.

## Risks
Relocation code is extremely sensitive to alignment, relocation record correctness, and cache coherency. Bugs here can yield a kernel that jumps into incorrectly patched text or stale I-cache lines. The optional DT relocation path is another subtle area because the DT may be embedded, appended, or external.

## Test/build signals
Build signals include correct generation of relocation metadata and successful linking of weak hooks. Runtime signals are successful boot with and without KASLR, correct panic relocation reporting, and proper DT availability after relocation when the chosen destination overlaps the original DT placement.
