# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/dma/Kbuild

## Purpose
Defines the build membership for the Nouveau DMA engine implementation. It lists the base engine, generation-specific constructors, and user DMA object implementations that are linked into `nvkm-y`.

## Important APIs and Data Structures
The file is a Kbuild fragment rather than C code. Its important entries are `base.o`, generation objects `nv04.o`, `nv50.o`, `gf100.o`, `gf119.o`, `gv100.o`, and user objects `user.o`, `usernv04.o`, `usernv50.o`, `usergf100.o`, `usergf119.o`, and `usergv100.o`.

## Control Flow
Kbuild appends each object to `nvkm-y`; the kernel build then compiles these files into the Nouveau NVKM object set. There is no runtime control flow in this file.

## Dependencies
It depends on the enclosing Nouveau build system and on all listed source files compiling successfully with their headers.

## Integration Points
This fragment integrates the DMA engine into the larger `nvkm` link unit. Missing an object here would remove a constructor or DMA object class even if the source exists.

## Risks
The main risk is build skew: adding a new generation implementation or user object without updating this fragment would cause unresolved symbols or missing runtime support. Removing an object can silently drop class support until a constructor references it.

## Test and Build Signals
Build signals are the kernel build including all listed objects and no duplicate or missing symbol errors. Runtime signals are indirect: all generation-specific DMA constructors can find their `*_dmaobj_new` implementations.
