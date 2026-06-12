# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/Kbuild

## Purpose
This Kbuild fragment lists the Nouveau FIFO engine object files included in `nvkm-y`. It covers shared FIFO infrastructure, generation implementations, and user-facing FIFO objects.

## Important APIs and Data Structures
There are no C APIs here. The important content is the object list: shared `base.o`, `cgrp.o`, `chan.o`, `chid.o`, `runl.o`, `runq.o`; generation files from `nv04.o` through `gb202.o`; and user object files `ucgrp.o` and `uchan.o`.

## Control Flow
Kbuild appends each object file to `nvkm-y`; the kernel build system compiles and links them into the NVKM module.

## Dependencies
The list must match source files and cross-file symbols used by FIFO generation function tables. The listed files depend on each other through `priv.h`, `chan.h`, `cgrp.h`, `chid.h`, `runl.h`, and `runq.h`.

## Integration Points
This file integrates FIFO support into the larger Nouveau build. Missing entries would remove constructors, shared allocation logic, or user classes from the final module.

## Risks
Build drift is the main risk: adding a generation file without listing it removes support silently until an unresolved external appears elsewhere. Removing shared files breaks multiple generation objects.

## Test and Build Signals
The primary signal is successful Nouveau module compilation and link with FIFO constructors and user objects present.
