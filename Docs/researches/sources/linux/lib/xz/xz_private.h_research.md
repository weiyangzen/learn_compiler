# Research: sources/linux/lib/xz/xz_private.h

## Purpose
`xz_private.h` is the private portability and internal API header for the XZ decoder implementation. It adapts the decoder to kernel, pre-boot, and userspace-style builds, maps Kconfig symbols to local feature macros, defines decoder-mode predicates, and declares the internal LZMA2 and BCJ interfaces.

## Important APIs and Data Structures
- Environment includes and helpers: kernel builds include `linux/xz.h`, `linux/kernel.h`, `linux/unaligned.h`, and, outside pre-boot, slab/vmalloc/string headers.
- Feature macros: `XZ_DEC_X86`, `XZ_DEC_POWERPC`, `XZ_DEC_ARM`, `XZ_DEC_ARMTHUMB`, `XZ_DEC_SPARC`, `XZ_DEC_ARM64`, `XZ_DEC_RISCV`, `XZ_DEC_MICROLZMA`, and `XZ_DEC_BCJ`.
- Mode predicates: `DEC_IS_SINGLE()`, `DEC_IS_PREALLOC()`, `DEC_IS_DYNALLOC()`, and `DEC_IS_MULTI()`.
- Internal LZMA2 APIs: `xz_dec_lzma2_create()`, `xz_dec_lzma2_reset()`, `xz_dec_lzma2_run()`, and `xz_dec_lzma2_end()`.
- Internal BCJ APIs under `XZ_DEC_BCJ`: `xz_dec_bcj_create()`, `xz_dec_bcj_reset()`, `xz_dec_bcj_run()`, and `xz_dec_bcj_end()`.

## Control Flow
The header selects compile-time code paths before implementation files are compiled. If no decoder mode macro is explicitly selected, it enables all single, preallocated, and dynamic allocation modes. BCJ support is enabled either directly or when any architecture-specific BCJ macro is selected. Mode predicates are written so unsupported modes compile to constants and allow dead-code elimination.

## Dependencies
It depends on Kconfig-derived `CONFIG_XZ_DEC_*` symbols, the public XZ API in `linux/xz.h`, kernel allocation/string/unaligned helpers, and optionally userspace `xz_config.h` outside kernel builds.

## Integration Points
All XZ implementation files include this header. It is the shared contract between `xz_dec_stream.c`, `xz_dec_lzma2.c`, `xz_dec_bcj.c`, and pre-boot decompression consumers.

## Risks
- Incorrect feature macro mapping can compile out required filters or compile in references to missing objects.
- Mode predicate mistakes can change memory allocation behavior or single-call rewind expectations.
- Pre-boot builds have stricter availability constraints; adding kernel-only helpers outside guarded sections can break early decompression.

## Test/Build Signals
- Build should cover kernel normal, pre-boot, single-call-only, prealloc-only, dynalloc-only, and combined mode configurations.
- BCJ build tests should verify each `CONFIG_XZ_DEC_*` symbol maps to the corresponding local macro and that generic `XZ_DEC_BCJ` is enabled when needed.
