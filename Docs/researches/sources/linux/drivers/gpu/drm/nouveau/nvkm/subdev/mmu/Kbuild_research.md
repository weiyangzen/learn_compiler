# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/Kbuild

## Purpose
Declares the MMU subdevice, memory-object, VMM backend, and user-object object files included in the Nouveau `nvkm` build.

## Important APIs/Data Structures
The list includes core `base.o`, generation MMU files, memory helpers `mem*.o`, VMM core/backends `vmm*.o`, and user API wrappers `umem.o`, `ummu.o`, and `uvmm.o`.

## Control Flow
Kbuild appends each object to `nvkm-y`. The generation MMU files select memory and VMM backend constructors, while core/user files provide shared services.

## Dependencies
Depends on all listed object names matching source files. Some VMM backend objects are referenced by this build file even though they are outside this work item's source list.

## Integration Points
Integrates the MMU subsystem into the final Nouveau build, tying together hardware generation tables, memory allocation, VMM page-table logic, and user-facing NVIF objects.

## Risks
Build-list drift can omit backends or user APIs. Because generation files call constructors from VMM backend objects, removing any listed backend can cause unresolved symbols.

## Test/Build Signals
Build signal is all `nvkm/subdev/mmu/*.o` objects appearing in the aggregate and linking successfully. This file has no runtime path by itself.
