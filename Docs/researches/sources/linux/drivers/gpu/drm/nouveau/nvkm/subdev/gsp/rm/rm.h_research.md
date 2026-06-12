# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/rm.h

## Purpose
Defines the shared Nouveau RM abstraction used by GSP-backed drivers and declares cross-version RM API descriptors and helper entry points.

## Important APIs/Data Structures
Core structures are `nvkm_rm_impl`, `nvkm_rm`, `nvkm_rm_wpr`, and `nvkm_rm_api`, with nested API pointers for GSP, FIFO, GR, display, FBSR, and video engines. It declares R535 and R570 implementation tables, common client/MMU/GR/FBSR helpers, and R570 topology helpers.

## Control Flow
There is no direct execution. GSP firmware-interface code chooses an `nvkm_rm_impl`; generic RM/GSP code then follows the API pointers to perform boot, static-info import, object allocation, context setup, suspend/resume, and engine management.

## Dependencies
Depends on `subdev/gsp.h`, RM handles, Nouveau object/client types, and generated ABI structs named by forward declarations.

## Integration Points
This is the central contract between version-specific RM implementations and generic Nouveau GSP code. R535 and R570 source files both publish symbols declared here.

## Risks
Adding fields to these structs changes every implementation table. Missing forward declarations or wrong function signatures cause build failures; semantically wrong hook assignments cause version-specific runtime failures.

## Test/Build Signals
Strong compile and link coverage comes from all RM implementation tables. Runtime signals are successful GSP boot, object lifecycle, memory context setup, GR channel creation, and FBSR operations across firmware versions.
