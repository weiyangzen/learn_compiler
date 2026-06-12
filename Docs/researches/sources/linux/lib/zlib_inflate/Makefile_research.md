# Research: sources/linux/lib/zlib_inflate/Makefile

## Purpose
This Makefile defines the kernel zlib inflate composite object and its component source files.

## Important APIs/Data Structures
- `obj-$(CONFIG_ZLIB_INFLATE) += zlib_inflate.o` gates decompression support on the Kconfig symbol.
- `zlib_inflate-objs` lists `inffast.o`, `inflate.o`, `infutil.o`, `inftrees.o`, and `inflate_syms.o`.

## Control Flow
Kbuild includes `zlib_inflate.o` only when `CONFIG_ZLIB_INFLATE` is enabled, then links the listed implementation and export objects into that composite. The file itself contains no runtime logic.

## Dependencies
The Makefile depends on the source files in `lib/zlib_inflate` and on common zlib headers under the kernel include tree.

## Integration Points
The composite object supplies the decompression API exported by `inflate_syms.c`. The comments document the kernel-specific design choice that decompression uses caller-provided preallocated workspace rather than dynamic allocation in the hot path.

## Risks
Omitting an object causes link failures or missing exported symbols. Adding new implementation files requires updating this object list to keep built code and exported APIs aligned.

## Test/Build Signals
A `CONFIG_ZLIB_INFLATE` build validates object composition. Linker errors around `inflate_fast`, `zlib_inflate_table`, or exported zlib inflate functions indicate build-list drift.
