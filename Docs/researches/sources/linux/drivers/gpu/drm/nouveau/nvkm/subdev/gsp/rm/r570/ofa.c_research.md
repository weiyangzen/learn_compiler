# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/ofa.c

## Purpose
Provides the R570 RM engine API descriptor for OFA object allocation.

## Important APIs/Data Structures
Exports `const struct nvkm_rm_api_engine r570_ofa`. Its allocation class is `AMPERE_OFA`, allocation parameter size is `sizeof(NV_OFA_ALLOCATION_PARAMETERS)`, and it uses the R570 OFA ABI header.

## Control Flow
When the generic RM engine layer creates an OFA object, it reads this descriptor, allocates an RM object of the specified class, and sends an appropriately sized parameter block. This file has no active logic beyond the descriptor.

## Dependencies
Depends on `rm/engine.h` for the engine API contract and `nvrm/ofa.h` for the allocation payload type.

## Integration Points
Referenced by R570 RM implementation tables so OFA engines on supported GPUs use the R570 class/parameter ABI.

## Risks
A mismatched class or parameter size would make OFA allocation fail at firmware object creation. Since there is no local validation logic, the table entry must stay aligned with RM headers.

## Test/Build Signals
Build signal is successful link of `r570_ofa`. Runtime signal is successful OFA engine object allocation and absence of RM allocation errors for `AMPERE_OFA`.
