# Research: sources/linux/lib/zlib_deflate/Makefile

## Purpose
`zlib_deflate/Makefile` builds the kernel's modified zlib deflate compression object when `CONFIG_ZLIB_DEFLATE` is enabled.

## Important APIs and Data Structures
- `obj-$(CONFIG_ZLIB_DEFLATE) += zlib_deflate.o` enables the composite compression object.
- `zlib_deflate-objs := deflate.o deftree.o deflate_syms.o` lists the implementation, Huffman/tree support, and symbol-export components.
- The comments document that this zlib variant performs memory allocation ahead of time and that decompression lives under zlib inflate code.

## Control Flow
Kbuild creates `zlib_deflate.o` only when `CONFIG_ZLIB_DEFLATE` is selected. The composite object links `deflate.o`, `deftree.o`, and `deflate_syms.o` in that order.

## Dependencies
This Makefile depends on the Kconfig symbol `CONFIG_ZLIB_DEFLATE` and kbuild composite-object rules. The actual implementation dependencies are in the listed source objects, not in this Makefile.

## Integration Points
Kernel subsystems that need zlib compression depend on the exported symbols from the composite object. This Makefile is the build bridge between the compression implementation files and the global lib build.

## Risks
- Missing any of the composite objects would break compression functionality or symbol exports.
- Build configuration must keep deflate and inflate options separate; this file only covers compression.
- The ahead-of-time allocation model is an implementation contract that callers may rely on for constrained contexts.

## Test/Build Signals
- Build should verify `CONFIG_ZLIB_DEFLATE=y` and `CONFIG_ZLIB_DEFLATE=m` produce `zlib_deflate.o`.
- Link tests should confirm symbols from `deflate_syms.o` are exported and that compression users resolve against this object.
