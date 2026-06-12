# Research: sources/linux/arch/parisc/video/Makefile

## Purpose
This Makefile fragment wires the PA-RISC video helper into the architecture build when STI core support is enabled.

## Important APIs / Data Structures
Its only exported build rule is `obj-$(CONFIG_STI_CORE) += video-sti.o`, which conditionally adds the object to the archive for this directory.

## Control Flow
There is no runtime flow. Kbuild evaluates `CONFIG_STI_CORE`; if it is enabled, `video-sti.c` is compiled and linked, otherwise the directory contributes no object.

## Dependencies
It depends on Kbuild infrastructure and the `CONFIG_STI_CORE` Kconfig symbol provided elsewhere in the kernel tree.

## Integration Points
The file is the only build hook connecting `video-sti.c` into the PA-RISC architecture-specific video support path.

## Risks
If the config symbol changes name or semantics elsewhere, this file silently stops selecting the helper. The fragment is otherwise low risk because it contains no logic beyond object inclusion.

## Test / Build Signals
The primary signal is whether `video-sti.o` appears in the build when `CONFIG_STI_CORE=y` or `m`. Build logs and final object lists are the practical verification points.
