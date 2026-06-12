# Research: sources/linux/lib/xz/xz_dec_syms.c

## Purpose
`xz_dec_syms.c` centralizes module metadata and exported symbols for the XZ decompressor.

## Important APIs and Data Structures
- Always exported: `xz_dec_init`, `xz_dec_reset`, `xz_dec_run`, and `xz_dec_end`.
- Conditionally exported under `CONFIG_XZ_DEC_MICROLZMA`: `xz_dec_microlzma_alloc`, `xz_dec_microlzma_reset`, `xz_dec_microlzma_run`, and `xz_dec_microlzma_end`.
- Module metadata declares description, version, authors, and dual BSD/GPL license.

## Control Flow
The file has no runtime control flow beyond export and metadata declarations. Kbuild links it into the `xz_dec.o` composite object whenever `CONFIG_XZ_DEC` is enabled.

## Dependencies
It depends on `linux/module.h` for `EXPORT_SYMBOL()` and module metadata, and `linux/xz.h` for public function declarations.

## Integration Points
Other kernel code and modules use these exported symbols to allocate, reset, run, and free XZ decoder state. `xz_dec_test.c` depends on these exports when the tester is built as a module. MicroLZMA users see exports only when `CONFIG_XZ_DEC_MICROLZMA` is enabled.

## Risks
- Missing exports would break modular users even if the implementation builds.
- Exporting MicroLZMA symbols without matching implementation config would cause unresolved symbols; the `#ifdef` must match implementation guards.
- Version and license metadata affect module compatibility and diagnostics.

## Test/Build Signals
- Build should confirm `Module.symvers` or equivalent export metadata contains the base XZ API.
- Config tests should verify MicroLZMA symbols appear only with `CONFIG_XZ_DEC_MICROLZMA`.
