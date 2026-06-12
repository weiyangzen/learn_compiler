# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/Kbuild

## Purpose
Lists the graphics engine object files that are built into the Nouveau NVKM driver. It covers base GR infrastructure, generation-specific GR engines, and generation-specific GR context-generation sources.

## Important APIs/Data Structures
The file uses Kbuild `nvkm-y += ...` assignments. It includes `base.o`, many chipset engine implementations from NV04 through GA102, and context generator objects from `ctxnv40.o` through `ctxga102.o`.

## Control Flow
There is no runtime control flow. The build system reads this file and includes the listed objects in the `nvkm` aggregate target.

## Dependencies
Depends on Linux Kbuild semantics and relative object paths under `nvkm/engine/gr/`. Each listed object depends on its corresponding `.c` source and headers.

## Integration Points
This file is the build integration point for all GR sources in this subset, including `base.c`, `ctxgf100.c`, derivative GF/GK context files, and `ctxga102.c`. Adding or removing a GR implementation requires updating this list to affect the final driver binary.

## Risks
Missing object entries cause code to compile in isolation but not link into Nouveau. Extra stale entries break builds when source files are absent. Ordering is generally not a link-order API here, but unresolved symbols can surface if a referenced context helper object is omitted.

## Test/Build Signals
The primary signal is a successful kernel/Nouveau build where all listed object files exist and link. Runtime signals are indirect: chipsets relying on listed GR/context files can construct and initialize their graphics engines.
