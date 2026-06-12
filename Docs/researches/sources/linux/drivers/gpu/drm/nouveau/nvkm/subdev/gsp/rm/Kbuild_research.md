# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/Kbuild

## Purpose
This Kbuild fragment selects generic GSP-RM support objects, GPU metadata tables, and version-specific RM API implementations.

## Important APIs/Data Structures
It adds client, engine, GR, NVDEC, NVENC, chip metadata objects from TU1xx through GB20x, and includes R535/R570 subdirectory Kbuild files.

## Control Flow
There is no runtime flow. Build inclusion makes RM API tables and engine wrappers available to GSP chip files.

## Dependencies
It depends on parent GSP Kbuild inclusion and on versioned RM subdirectories.

## Integration Points
It connects chip-level GSP metadata to versioned RM RPC/control implementations.

## Risks
Missing objects break RM GPU references in chip files. Versioned Kbuild inclusion is required for firmware-interface tables that reference R535 or R570 RM APIs.

## Test/Build Signals
Successful NVKM build and linkage of all RM symbols is the signal.
