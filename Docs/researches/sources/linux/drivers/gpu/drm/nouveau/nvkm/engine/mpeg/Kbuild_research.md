# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/mpeg/Kbuild

## Purpose
Lists the MPEG engine objects that are built into the NVKM nouveau object set.

## Important APIs/Data Structures
The file uses `nvkm-y +=` Kbuild assignments for `nv31.o`, `nv40.o`, `nv44.o`, `nv50.o`, and `g84.o`.

## Control Flow
No runtime control flow exists. During kernel build, Kbuild appends these objects to the nouveau NVKM build list.

## Dependencies
Depends on the surrounding kernel Kbuild system and source files in the same MPEG directory.

## Integration Points
Controls whether the generation-specific MPEG constructors and shared helpers are linked into the driver.

## Risks
Removing an object breaks constructor availability for the affected hardware generation. Ordering is simple but missing base-generation files would cause link failures.

## Test/Build Signals
Build signal is that all listed `.o` files compile and link. Runtime signal is availability of the corresponding MPEG engine constructors.
