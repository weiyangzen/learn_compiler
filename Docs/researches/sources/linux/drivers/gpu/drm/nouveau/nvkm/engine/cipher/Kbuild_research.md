# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/cipher/Kbuild

## Purpose
This Kbuild fragment adds the Nouveau cipher engine implementation to the NVKM object list.

## Important APIs/Data Structures
- `nvkm-y += nvkm/engine/cipher/g84.o` appends the G84 cipher backend object to the built-in Nouveau NVKM object aggregation.

## Control Flow
There is no runtime control flow. Build-time inclusion causes `g84.c` to be compiled and linked whenever the surrounding NVKM build includes this Kbuild fragment.

## Dependencies
The fragment depends on the higher-level Nouveau Kbuild system collecting `nvkm-y` entries. The referenced source is `sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/cipher/g84.c`.

## Integration Points
This is the build integration point for the cipher engine. Without this line, `g84_cipher_new()` and related static engine code would not be present in the compiled driver.

## Risks
The file currently includes only one backend. Removing or renaming the object without updating chip tables that reference cipher support would create link or feature gaps. Adding future cipher files requires explicit Kbuild updates.

## Test/Build Signals
Kernel build output should compile `nvkm/engine/cipher/g84.o`. Link failures involving `g84_cipher_new` would indicate this build entry or related declarations are broken.
